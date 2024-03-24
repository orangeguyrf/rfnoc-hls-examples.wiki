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

# Testbenching
## SystemVerilog Testbench

## MATLAB Integrated Testbench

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