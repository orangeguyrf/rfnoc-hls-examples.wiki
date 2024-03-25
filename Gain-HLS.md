# Background
This module seeks to replicate the gain example in the [Getting Started with RFNoC](#1) documentation, and the [RFNoC 4 Workshop](#2), moving all arithmetic logic to the HLS C++ code. We also introduce writing effective testbenches in SystemVerilog, and integrating MATLAB to further abstract testbench logic to a high level language. 

In the end we will demonstrate an RFNoC block generated and tested with a majority of programming done in higher level languages that DSP engineers may be more familiar with.

## Design Requirements
We will impose some design requirements to meet for the gain block:
1. All arithmetic is performed in the HLS module
2. Applying gain correctly saturates the respective IQ sample, which is expected in an analogue amplifier
3. The value of the gain can be set through the testbench
4. The value of the gain can be a non-integer value

When these requirements are met in the HLS module, we will point them out. At the end, testbenches will be designed to demonstrate success.


# HLS Module
The HLS module is added to the RFNoC project using the convention presented in **Previous Section**, complete with the same folder structure and TLC script. The Makefile is also adjusted as discussed and presented here:

```make
RFNOC_OOT_SRCS += $(addprefix $(dir $(abspath $(lastword $(MAKEFILE_LIST)))), \
rfnoc_block_hlsgainblock.v \
noc_shell_hlsgainblock.v \
)

# get absolute path of This MakeFile and find all HLS sources
HLS_DIR := $(addprefix $(dir $(abspath $(lastword $(MAKEFILE_LIST)))), hls-srcs/gain-hls/solution1/syn/verilog)
HLS_SRCS := $(shell find $(HLS_DIR) -name '*.v*')

# add HLS sources from above
RFNOC_OOT_SRCS += $(HLS_SRCS) 
```

## HLS Source Code Details
Refer to [Appendix A] for the source code in its entirety. In this section we cover specific behavior details of the HLS and how they relate to the design requirements.

### Int16 Saturating Behavior
We define a type int16 which is derived from the ap_fixed behavior:
```cpp
typedef ap_fixed<16,16,AP_RND_ZERO,AP_SAT> int16;
```
The [Vitis HLS documentation](#4) covers the choices in the ap_fixed template. The choices made are described below:
```cpp
ap_fixed<W,I,Q,O>
```
* W: 16 bit word length (I and Q are both 16-bit integers, totalling in 32-bits for an IQ sample)
* I: 16 bits represent the integer value of the word. Because IQ samples are integers, no bits should be used for fractional bits.
* Q: AP_RND_ZERO quantization mode. This will round arithmetic results to zero when a higher precision ap_fixed type is used.
* O: AP_SAT overflow mode. This will ensure the saturation behavior for IQ samples, instead of the default wrap around.

### Implementing a Register on the Interface for the Gain Value
As discussed in the [previous section], the gain value that is stored in the RFNoC block can be passed to the HLS module by declaring a scalar variable on the interface. We used the int16 type, but any precision ap_fixed type could be used. We also add in an HLS pragma:
```cpp
// set gain register with no handshake signals
	#pragma HLS INTERFACE mode=ap_none port=gain_register
```
This pragma declares the gain_register port has no associated handshake. When we connect the gain_register port to the RFNoC block register storing the gain value, the HLS module will use the value on the next clock cyle with no additional signals needed.

### Handling AXIS Data
Similar to the addsub case study, we choose to ignore the cannonical form for operating on AXIS data packets.

## Verifying Intefaces with Synthesis Report
A typical step in using HLS is to inspect the synthesized Verilog and the synthesis report to confirm that all necessary signals are generated on the interface, and no additional signals are generated. The report confirms the input and output behavior of the AXIS interfaces, which is driven by either reading or writing to the respective stream:

![4632c8b599f4fdae486c22d1ddfba176.png](./4632c8b599f4fdae486c22d1ddfba176.png)

We can see that the streams are correctly declared, with 32-bit data and the AXIS signals, the gain_register is a 16-bit input, and the module control signals are only the clock and reset signals.

The Verilog for the module also confirms the correct signals are available:
```verilog
module gain_hls (
        ap_clk,
        ap_rst_n,
        inStream_TDATA,
        inStream_TVALID,
        inStream_TREADY,
        inStream_TKEEP,
        inStream_TSTRB,
        inStream_TLAST,
        outStream_TDATA,
        outStream_TVALID,
        outStream_TREADY,
        outStream_TKEEP,
        outStream_TSTRB,
        outStream_TLAST,
        gain_register
);
```

# RFNoC Block Implementation
Refer to [Appendix B] for the user logic section verilog source code. 

## Adding a Register
We implement identical verilog to the [RFNoC Workshop 4](#2) gain example section. If we had other registers, they would be implemented and connected similarly. The register has an address of 16, and a default value of 1 for the gain, which will imply a passthrough. All of the handshake signals necessary for a successful CtrlPort transaction are present.

## Using the HLS Module
Because of the Makefile additions, we can instantiate the gain_hls module in the user logic section. All of the modules signals are connected. Note that TKEEP is not used by RFNoC, but it is still connected for completeness.

To complete the addition of the HLS module, we need to handle the RFNoC context interface data. We do this by using a passthrough, which is the default behavior when the block is generated by the rfnocmodtool.

# Writing Testbenches
We need to design testbenches that show we can successfully do the following:
1. Write to the gain register
2. Read the gain register
3. Confirm the AXIS transaction works
4. Confirm the gain is being applied
5. Confirm the saturation behavior

Cases 3-5 will be done with a MATLAB integration.

When running testbenches, it can be very helpful to use the Vivado Waveform Viewer (WFV) to see behavior of the block every clock cycle. This can be used to ensure CtrlPort transactions occure, the gain register is changing appropriately, the AXIS transaction is, and the iteration interval (II) is as desired. Throughout this section, we will show the relevant testbenches occuring with the WFV.

For this section, we run the testbench from the fpga directory using make:
```make
make xsim //CLI simulation
make xsim GUI=1 //Open and leave open the Vivado for the simulation
```

## SystemVerilog Testbench
### Write Register Test
For writing to the gain register, we can use the RFNoC provided blk\_ctrl.reg\_write() function. The only thing that we need to know is the register address parameter name that was assigned in the RFNoC block verilog. In this case, it is REG\_GAIN\_ADDR, resulting in the test case below, which uses a gain value of 2:
```systemverilog
begin
    logic [31:0] write_val;
    test.start_test("Verify write user register", 5us);
    
    write_val = 2;
    blk_ctrl.reg_write(dut.REG_GAIN_ADDR, write_val);      
	test.end_test();
end
```
The CtrlPort handshake is shown in the WFV, and shows that the write request occurred correctly, and that the gain value was passed to the HLS module as intended. The master request write signal (purple signal) is asserted, and the assertion implies the request address and request data (both white registers) have valid data. The request must be acknowledged (blue signal). The default instantiation value for the gain is 1, and this test successfully writes the value of 2, as shown in both the reg\_gain (RFNoC block register) and gain\_register (HLS interface):

![ac5d96c41ba05b1e061e947aa577df0a.png](./ac5d96c41ba05b1e061e947aa577df0a.png)

### Read Register Test
Reading the gain value back is similar and uses blk_ctrl.reg_read(). We additionally check if the read value is the same as the write value, and assert an error that will fail the test case if it is not:
```systemverilog
begin  
    logic [31:0] write_val, read_val;
    test.start_test("Verify write then read user register", 5us);
    write_val = 2;
    blk_ctrl.reg_read(dut.REG_GAIN_ADDR, read_val);
    `ASSERT_ERROR(
    read_val == write_val, "Write then read for user register is incorrect");
    
    test.end_test();
end
```
![a317ea859585bffbe2876b950410ffc9.png](./a317ea859585bffbe2876b950410ffc9.png)
## MATLAB Integrated Testbench
Using the [RFNoC-Matlab] custom package, a test using matlab generated samples can be made. The test reads data from a matlab generated dat file, sends the data to the DUT using the RFNoC testbench framework, and then writes the results to a dat file. We assume the MATLAB package and SystemVerilog helper functions are installed according to the repository instructions. Using this package, all of the logic of the testbench is moved to the MATLAB.

The test data and the MATLAB scripts are stored in the fpga directory directory, per test. We only define one test case, but will invesitgate the block behavior using it:
```bash
~/rfdev/rfnoc-hlstutorial/rfnoc/fpga/rfnoc_block_hlsgainblock/testbench-data/apply-gain
```
### Generating Testbench Data
We use MATLAB to generate a sinusoid of IQ samples, and multiply them by the gain to get the expected result. The IQ samples are generated by converting the sinusoid vector to int16:
```matlab
%testbench logic
gain = 2;

% define signal
nSamples = 1:SPP;
amplitude = 21000;
periods = 3;
cosVector = amplitude*exp(1i*2*pi*nSamples./SPP.*periods);

% generate input In16 and multiply by gain
inputStream.I = int16(real(cosVector));
inputStream.Q = int16(imag(cosVector));

outputStream.I = inputStream.I*gain;
outputStream.Q = inputStream.Q*gain;
```
The data generated is displayed below, and shows that the sinusoid is "clipped" as we expect from a input amplitude of 21,000 and a gain of 2:
![e56ca36aabddee34db060f7728ab5ce4.png](./e56ca36aabddee34db060f7728ab5ce4.png)
If the HLS module works correctly, then we should see the same output data after running the testbench.

### Using Data in RFNoC Testbench
Using the RFNoC-Matlab package, we can implement the testbench using simple steps. No logic should be in the SystemVerilog testbench, and it should be implemented with a combinaiton of reading and writing necessary registers, and sending/recieving packets. The results will be written to a file that can be used in MATLAB.

Refer to [Appendix C] for the full test case SystemVerilog implementation.

1. Declare IQPair stuctures, filepaths, and integer filedescriptors
```systemverilog
logic [31:0] write_val, read_val;
IQPair iqPair, Recv_iqPair;
string inputFile, outputFile, gainFile, resultsFile;
int fdInput, fdOutput, fdGain, fdResults;

inputFile = "/home/user/rfdev/rfnoc-hlstutorial/rfnoc/fpga/rfnoc_block_hlsgainblock/testbench-data/apply-gain/input.dat";
outputFile = "/home/user/rfdev/rfnoc-hlstutorial/rfnoc/fpga/rfnoc_block_hlsgainblock/testbench-data/apply-gain/results.golden.dat";
gainFile = "/home/user/rfdev/rfnoc-hlstutorial/rfnoc/fpga/rfnoc_block_hlsgainblock/testbench-data/apply-gain/gain.dat";
resultsFile = "/home/user/rfdev/rfnoc-hlstutorial/rfnoc/fpga/rfnoc_block_hlsgainblock/testbench-data/apply-gain/tb_results.dat"; 
```
2. Open the filedescriptors and store any register values needed. In this case, the gain value used in the testbench is stored in _gain.dat_
```systemverilog
test.start_test("Matlab Apply Gain Test", 5us);
    fdInput = OpenFile(inputFile);
    fdOutput = OpenFile(outputFile);
    fdGain = OpenFile(gainFile);
    fdResults = OpenFile(resultsFile, "w");
      
    // get gain value from gain file
    write_val = ReadSingleVal(fdGain);
    blk_ctrl.reg_write(dut.REG_GAIN_ADDR, write_val);
```
3. Read the IQ samples and send them to the block, then recieve them
```systemverilog
send_samples = {};
for (int i=0; i < SPP; i++) begin
    iqPair = ReadIQSamples(fdInput);
    send_samples.push_back({iqPair.Q, iqPair.I}); //32-bit IQ
end

blk_ctrl.send_items(0, send_samples);
blk_ctrl.recv_items(0, recv_samples);

for (int i=0; i <SPP; i++) begin
    Recv_iqPair = ReadIQSamples(fdOutput);
    WriteIQSamples(fdResults, Recv_iqPair);           
end
```
4. Close the filedescriptors 
```systemverilog
    CloseFile(fdInput);
    CloseFile(fdOutput);
    CloseFile(fdGain);
    CloseFile(fdResults);
test.end_test();
```



## Test Results
### AXIS Transaction
Using the WFV, we can inspect the AXIS transaction that takes place in the HLS module. We need to confirm the READY, VALID, and LAST signal behavior, so if necessary optimizations to the HLS can be made. We look at the whole transaction first. Two things are evident: 
1. The LAST signal is present on both the input and the output, which is good
2. The II is greater than 1, which could pose a problem

![8f58d28eb59208f807d02dae6297715c.png](./8f58d28eb59208f807d02dae6297715c.png)

Zooming in on a single sample, we can see that the inStream_TREADY (the HLS module, as the consumer) is only ready every 6 clock cycles. The inStream_TDATA shifts accordingly, as a single sample in the 64 sample packet is transvered every clock cycle that TREADY and TVALID are both high. 

![f9e460fb0eaa34ebfd8f6f83d63ba9a1.png](./f9e460fb0eaa34ebfd8f6f83d63ba9a1.png)

Lets compare this simulated II of 6 to the Vitis HLS report:

![df569352fd7d4357d9f69caddfbf143b.png](./df569352fd7d4357d9f69caddfbf143b.png)

The II that was reported after synthesis is indeed 6 clock cycles. The latency is 5 cycles, once a sample is transfered every II=6 cycles, it will take 5 cycles to receive an output.

Zooming into the TLAST section, we can see that the inStream_TLAST (RFNoC, as producer) is raised, and some cycles later, the outStream_TLAST is raised. We see that the HLS now always raises READY, and the RFNoC block READY is low, most likely because of the testbench framework.

![cc8acbe87471724f0b5e549e94f41684.png](./cc8acbe87471724f0b5e549e94f41684.png)

### Applying Gain
Plotting the recieved samples in MATLAB shows that the gain is being applied correctly, and the saturation occurs as expected. There is no error between the expected output and the block output, and the signal clips:

![f2ef1918d883fab082e00aa5f558cfb2.png](./f2ef1918d883fab082e00aa5f558cfb2.png)

# Conclusion
The purpose of this module was to demonstrate abstract integration of a custom HLS module into RFNoC, and test the module with MATLAB. Our design goals were
1. All arithmetic is performed in the HLS module
2. Applying gain correctly saturates the respective IQ sample, which is expected in an analogue amplifier
3. The value of the gain can be set through the testbench
4. The value of the gain can be a non-integer value

The HLS module was shown to do all of the arithmetic, with no logic performed in either SystemVerilog or Verilog. The results section showed that there was no error between the expected and RFNoC outputs. The value of the gain was set in the testbench, as well as set by reading a dat file for further integration with MATLAB.

The AXIS transaction results showed that there are optimizations to be made in the HLS. Since those would be purely implemented in the C++, they are not discussed here. However, it is easy to see how valuable using the Vivado Waveform Viewer is. We can confirm that the Vitis HLS report is correct, and also use this to see direct causation between a change in the HLS, to its effect at the clock cycle level.


# References

# Appendix A: HLS Source Code
```cpp
#include <ap_axi_sdata.h>
#include <hls_stream.h>
#include <complex>
#include <ap_fixed.h>

typedef ap_fixed<16,16,AP_RND_ZERO,AP_SAT> int16;
typedef std::complex<int16> sc16;
typedef hls::axis<sc16,0,0,0> axis_packet;

void apply_gain(hls::stream<axis_packet>& inStream,
				hls::stream<axis_packet>& outStream,
				int16 gain)
{
	// declare temp inputs and read to them
	axis_packet in_temp;
	inStream.read(in_temp);

	// declare output temp and perform multiplication
	axis_packet out_temp;
	out_temp.data = in_temp.data*gain;
	out_temp.last = in_temp.last;

	// write result to output streams
	outStream.write(out_temp);
}

void gain_hls(hls::stream<axis_packet>& inStream,
			  hls::stream<axis_packet>& outStream,
			  int16 gain_register)
{
	// remove ap control ports since no signals will be present
	#pragma HLS INTERFACE ap_ctrl_none port=return

	// set in and out to axis
	#pragma HLS INTERFACE mode=axis port = inStream
	#pragma HLS INTERFACE mode=axis port = outStream

    // set gain register with no handshake signals
	#pragma HLS INTERFACE mode=ap_none port=gain_register

	apply_gain(inStream, outStream, gain_register);
}
```

# Appendix B: User Logic Verilog Code
```verilog
 //---------------------------------------------------------------------------
  // User Registers
  //---------------------------------------------------------------------------
  // Note: Register addresses increment by 4
  localparam REG_GAIN_ADDR    = 5'h10; // Address for example user register
  localparam REG_GAIN_DEFAULT = 1; // Default value for user register (passthrough)

  reg [31:0] reg_gain = REG_GAIN_DEFAULT;

  always @(posedge ctrlport_clk) begin
    if (ctrlport_rst) begin
      reg_gain = REG_GAIN_DEFAULT;
    end else begin
      // Default assignment
      m_ctrlport_resp_ack <= 0;

      // Read user register
      if (m_ctrlport_req_rd) begin // Read request
        case (m_ctrlport_req_addr)
          REG_GAIN_ADDR: begin
            m_ctrlport_resp_ack  <= 1;
            m_ctrlport_resp_data <= reg_gain;
          end
        endcase
      end

      // Write user register
      if (m_ctrlport_req_wr) begin // Write requst
        case (m_ctrlport_req_addr)
          REG_GAIN_ADDR: begin
            m_ctrlport_resp_ack <= 1;
            reg_gain            <= m_ctrlport_req_data[31:0];
          end
        endcase
      end
    end
  end


  //---------------------------------------------------------------------------
  // User Logic
  //---------------------------------------------------------------------------
  
  gain_hls inst_gain_hls (
	.ap_clk					(axis_data_clk),
	.ap_rst_n				(~axis_data_rst),
	
	.inStream_TDATA 		(m_in_payload_tdata),
	.inStream_TVALID 		(m_in_payload_tvalid),
	.inStream_TREADY 		(m_in_payload_tready),
	.inStream_TLAST 		(m_in_payload_tlast),
	.inStream_TKEEP 		(m_in_payload_tkeep),
	
	.outStream_TDATA		(s_out_payload_tdata),
	.outStream_TVALID 		(s_out_payload_tvalid),
	.outStream_TREADY 		(s_out_payload_tready),
	.outStream_TLAST		(s_out_payload_tlast),
	.outStream_TKEEP		(s_out_payload_tkeep),
	
	.gain_register 			(reg_gain)
  );
  
  // Context data, we are not doing anything with the context
  // (the CHDR header info) so we can simply pass through unchanged
  assign s_out_context_tdata  = m_in_context_tdata;
  assign s_out_context_tuser  = m_in_context_tuser;
  assign s_out_context_tlast  = m_in_context_tlast;
  assign s_out_context_tvalid = m_in_context_tvalid;
  assign m_in_context_tready  = s_out_context_tready;
```

# Appendix C: MATLAB Testbench Source Code
```systemverilog
begin
    logic [31:0] write_val, read_val;
    IQPair iqPair, Recv_iqPair;
    string inputFile, outputFile, gainFile, resultsFile;
    int fdInput, fdOutput, fdGain, fdResults;
    
    write_val =2;
    inputFile = "/home/user/rfdev/rfnoc-hlstutorial/rfnoc/fpga/rfnoc_block_hlsgainblock/testbench-data/apply-gain/input.dat";
    outputFile = "/home/user/rfdev/rfnoc-hlstutorial/rfnoc/fpga/rfnoc_block_hlsgainblock/testbench-data/apply-gain/results.golden.dat";
    gainFile = "/home/user/rfdev/rfnoc-hlstutorial/rfnoc/fpga/rfnoc_block_hlsgainblock/testbench-data/apply-gain/gain.dat";
    resultsFile = "/home/user/rfdev/rfnoc-hlstutorial/rfnoc/fpga/rfnoc_block_hlsgainblock/testbench-data/apply-gain/tb_results.dat"; 
        
    test.start_test("Matlab Apply Gain Test", 5us);
    	fdInput = OpenFile(inputFile);
        fdOutput = OpenFile(outputFile);
        fdGain = OpenFile(gainFile);
        fdResults = OpenFile(resultsFile, "w");
          
        // get gain value from gain file
        write_val = ReadSingleVal(fdGain);
        blk_ctrl.reg_write(dut.REG_GAIN_ADDR, write_val);
        
        // make packet with IQ pairs
        send_samples = {};
        for (int i=0; i < SPP; i++) begin
            iqPair = ReadIQSamples(fdInput);
            send_samples.push_back({iqPair.Q, iqPair.I}); //32-bit IQ
        end
    
        blk_ctrl.send_items(0, send_samples);
        blk_ctrl.recv_items(0, recv_samples);
        
        for (int i=0; i <SPP; i++) begin
            Recv_iqPair = ReadIQSamples(fdOutput);
            WriteIQSamples(fdResults, Recv_iqPair);           
        end
        
        `ASSERT_WARNING(recv_samples.size() == SPP,
        $sformatf("Received payload didn't match size of payload sent: SSP = %2d, sent %2d samples, recieved %3d samples", SPP, send_samples.size(), recv_samples.size()));
      
      blk_ctrl.reg_read(dut.REG_GAIN_ADDR, read_val);
      `ASSERT_ERROR(
        read_val == write_val, "Read value of user register after sample passthrough is incorrect");

        CloseFile(fdInput);
        CloseFile(fdOutput);
        CloseFile(fdGain);
        CloseFile(fdResults);
    test.end_test();
end
```