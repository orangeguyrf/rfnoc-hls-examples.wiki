In the previous section **Reviewing Creating a Custom RFNoC Block**, an hlsgainblock was created. We follow on with the new block and present a repeatable method of integrating HLS with the new block. We present adding an HLS project to the block folder, and the necessary additions to the Make file. We also connect it to past projects and current conventions when using Vitis HLS.

The HLS being successful with RFNoC heavily relies on proper implementation of "interfaces" on in the HLS module. We present rules for using the RFNoC AXI-Stream interface to operate on IQ data, and the ControlPort interface for reading and writing registers.

# Starting a New Vitis HLS Project
## Managing project directories
We begin the integration of HLS with some project directory organization. A new *hls-srcs* directory is added in the fpga directory:
```sh
~/rfdev/rfnoc-hlstutorial/rfnoc/fpga/rfnoc_block_hlsgainblock/hls-srcs
```
## Selecting the Proper Device
Using the Vitis HLS GUI, a project can be started in the hls-srcs directory. We do not need to worry about adding sources or testbench files yet. The device should be the device of the users target device, which can be derived from the Xilinx product ID listed in:
```sh
~/rfdev/fpga/usrp3/top/<device>/setup.sh
```
| Name Project | Skip Adding Sources | Use Correct Device (X310 Shown) |
| ------- | ------- | ------- |
|![Screenshot from 2024-03-18 18-27-51](https://github.com/orangeguyrf/rfnoc-hls-examples/assets/163706579/e7bfea2f-5374-4b1e-8c5b-6ce935115842)|![Screenshot from 2024-03-18 18-28-43](https://github.com/orangeguyrf/rfnoc-hls-examples/assets/163706579/1114fdae-e605-4f1f-8177-8c22db40072c)|![Screenshot from 2024-03-18 18-45-15](https://github.com/orangeguyrf/rfnoc-hls-examples/assets/163706579/9285e1de-acfb-4952-aa60-22321d3dc07b)|

In this project, we use the X310 Device, so we choose the kintex-7 xc7k410tffg900-2 device in the search bar. See appendix A for a list of the devices in the USRP products.

## Adding Source and Testbench Files
When the project is open in the Vitis HLS GUI, new sources and testbench files can be added by right clicking their respective folders in the explorer panel. We generate the source and testbench in the *hls-srcs/<project>/* directory, outside the projects *solution1* directory. This is so the solution and its settings could be reinitialized if desired, without losing the files. This follows the convention of [other HLS tutorial projects](#1).

## Writing a TCL Script to Synthesize the Project
Once a project is setup, the HLS workflow follows a familiar pattern:
1. Make edits to C++ source file
2. Run C Simulation
3. Run C Synthesis
4. Optional - run cosimulation

Steps 2-4 are can be done with the Vitis HLS GUI, but they can also be done using a TCL script, so a user could move repetitive steps out of the Vitis HLS GUI if desired. An example TCL script for this project is derived from similarly from [convention](#1), and stored in the hls-srcs directory as *run_hls.tcl*:
```tcl
open_project -reset gain-hls

#add design files
add_files  gain-hls/gain-hls.cpp

#add testbench and other files
add_files -tb gain-hls/gain-hls_testbench.cpp

# set top-level function
set_top gain_hls

#create solution
open_solution -reset solution1

set_part {xc7k410tffg900-2}
create_clock -period 10

# run csim and csynth
csim_design 
csynth_design

exit
```
Using this script, minor edits needed for C compilation and C synthesis can use a lighter weight text editor or IDE. The Vitis HLS IDE is not the most feature rich for editing. The script can be run from the bash with the vitis CLI mode (recall that vitis is an alias defined in the custom environment variables):
```sh
$ vitis -f run_hls.tcl
```

# Adding HLS Output to RFNoC Makefile Sources
When running HLS csynth, a minor in C++ source code can result in a new verilog file being generated, or a previous file being deleted. We do not want to add and remove files constantly to the RFNoC makefile.srcs, so we present a minor edit that can be added at the beginning of a block design. Note that if the rfnoc_create_verilog.py tool is used, these edits will need to be redone.
The Makefile.srcs in question is in the rfnoc block fpga directory: 
```sh
~/rfdev/rfnoc-hlstutorial/rfnoc/fpga/rfnoc_block_hlsgainblock/Makefile.srcs
```
Before the edit, the make file simply contains adding the rfnoc block and noc shell verilog sources:
```make
#
# Copyright 2024 Ettus Research, a National Instruments Brand
#
# SPDX-License-Identifier: LGPL-3.0-or-later
#

##################################################
# RFNoC Block Sources
##################################################
# Here, list all the files that are necessary to synthesize this block. Don't
# include testbenches!
# Make sure that the source files are nicely detectable by a regex. Best to put
# one on each line.
# The first argument to addprefix is the current path to this Makefile, so the
# path list is always absolute, regardless of from where we're including or
# calling this file. RFNOC_OOT_SRCS needs to be a simply expanded variable
# (not a recursively expanded variable), and we take care of that in the build
# infrastructure.

RFNOC_OOT_SRCS += $(addprefix $(dir $(abspath $(lastword $(MAKEFILE_LIST)))), \
rfnoc_block_hlsgainblock.v \
noc_shell_hlsgainblock.v \
)
```
Add the additional lines shown below:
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
The path in the *HLS_DIR* assignment includes only the name of the project (in this case *gain-hls*). Otherwise, these additional lines can be added for any RFNoC-HLS project derived from this Wiki.

# Deriving HLS Requirements from the RFNoC Spec
Note that in this section AXI-Stream, AXIS, and axis are used interchangeably.
The goal of the HLS block is to remove as much user logic verilog from the block implementation. We can use the [AXI-Stream](#3) interface used by RFNoC to pass incoming data directly into the HLS module. The HLS module, as the consumer in this case, needs to provide a correct "handshake" that is derived from the [RFNoC Spec](#2).

## Requirements for RFNoC Data-Plane (AXI-Stream Interface)
Section 2.3.3 of the RFNoC Spec covers the low level AXIS-CHDR interface, the AXIS-DATA interface, and the AXIS-PAYLOAD interface. Note that the interface here means the interface RFNoC provides, which includes the basic AXIS interface and additional optional signals. We focus only on the AXIS interface for simplicity. 

### AXIS-PAYLOAD Interface
The AXIS-PAYLOAD interface provided by RFNoC provides the following signals:
* axis_payload_clk
* axis_payload_rst
* s_&lt;name&gt;\_payload\_&lt;signal&gt;
* m_&lt;name&gt;\_payload\_&lt;signal&gt;

Where *name* is an input or output that is generated from the block description YAML file, and *signal* is the associated signal from the AXIS interface. The required signals for the AXIS-PAYLOAD handshake and data transfer into and out of the HLS block are the same as the basic AXIS signals:
* TDATA (producer -> consumer)
* TLAST (producer -> consumer)
* TVALID (producer -> consumer)
* TREADY (consumer -> producer)

The interface is simple, the consumer block raises TREADY when it is ready to process data. The producer block writes TDATA to a register and raises TVALID. When TVALID and TREADY are both logic HIGH, TDATA is transfered to the consumer. On the final transfer, the producer must raise TLAST:
![Screenshot from 2024-03-18 21-53-25](https://github.com/orangeguyrf/rfnoc-hls-examples/assets/163706579/e9290e19-7b82-4f2c-bf77-a01a0103887e)

## Requirements for RFNoC Control Plane
Section 2.3.2 of the RFNoC Spec covers the Control-Plane, which offers two lower throughput interfaces for controlling logic in a block: the AXIS-Ctrl and CtrlPort interfaces. The AXIS-Ctrl uses the AXIS interface to provide the control packet to the user, and it is up to the user to properly decode the packet and use the data appropriately. The CtrlPort interface provides a simpler interface by having the NoC shell handle the AXIS-Ctrl packet, and expose the resulting data through a handshake.
A user can choose which interface is available through the block description YAML file.

### Control Port Interface
The CtrlPort interface is utilized in the gain example, and provides single 32 bit register read/write transactions. Transactions are only completed if the proper handshake is provided, and take a minimum of two clock cycles before being available. The clock in this case is the ctrlport_clk, not the data-plane clock or ce_clk. An example of the read and write transaction is show below, taken from the RFNoC Spec:
![rfnoc_ctrlport_trans](https://github.com/orangeguyrf/rfnoc-hls-examples/assets/163706579/da758ca2-2bfd-44c1-ac66-886380c7ff9a)

To use the CtrlPort interface with an HLS module, we need to be able to complete the handshake. There are three ways of doing this:
1. Complete the handshake in the RFNoC block implementation, and connect the user register to the HLS module
2. Augment an HLS handshake (for example ap_hs) using the RFNoC block implementation. This can be done, but sometimes has unexpected results
3. Design a custom interface in the HLS source using a structure

The simplest way is option (1), and that is the preferred way of this Wiki. The handshake is provided when a new block is generated with rfnocmodtool. When using option (1), the HLS module will simply use whatever value is stored in the connected user register, without additional transactions. Since this method aligns with the intent of only using boiler plate verilog in a RFNoC-HLS block, we do not explore the other options. The handshake boiler plate with a filler HLS module is shown below:
```verilog
ADD EXAMPLE
```

# Programming Rules for RFNoC-HLS Integration
In this section, we present common programming rules for getting started with RFNoC-HLS. These rules cover connecting an HLS module to and RFNoC block and getting desired behavior, as well as using data types for IQ. At the end, we present a case study that shows some of these rules in the addsub RFNoC block.

## Use hls::stream<> for IQ Data
The hls::stream<> template needs to be used whenever using AXI-Stream interfaces (the interface for the RFNoC Data-Plane). hls::stream<> can be thought of as a transport packet that wraps the desired data type. The stream comes with functions to read and write (with optional non-blocking versions). When reading from the stream, the specified data type is read and should be put into a temporary variable of the stream type. The writing operation is similar:
```cpp
hls::stream<uint8_t> &stream_packet_in;
hls::stream<uint8_t> &stream_packet_out;
uint8_t example_int; // type matches type in packet

stream_packet_in.read(example_int); //Read from input stream

stream_packet_out.write(example_int); //write to output stream
```
[Xilinx documentation](#3) notes that when streams are passed into and out of functions, they must be passed by reference:
```cpp
void stream_function (
      hls::stream<uint8_t> &strm_out,
      hls::stream<uint8_t> &strm_in,
     uint16_t strm_len //scalar term is not a stream!
    )
```

## Compiler Directives for RFNoC
Anytime an hls::stream<> type is declared *on the top level function interface*, a compiler directive is needed. If it is not used, Vitis HLS compiler will throw an error:
```cpp
#pragma HLS INTERFACE mode=axis port = strm_in
#pragma HLS INTERFACE mode=axis port = strm_out
```
The HLS compiler will automatically infer if a port is an input or output (producer or consumer) based on the logic in the C++ code. A stream that is written to will be an output, and a stream that is read from will be an input.

Additionally, Vitis HLS default behavior is to synthesis the module with *block control ports* that provide *continue* and *ready* signals. The defualt behavior of an RFNoC block is to not provide these control signals, to the HLS module should not have them:
```cpp
#pragma HLS INTERFACE ap_ctrl_none port=return
```
A user should familiarize themselves with HLS optimization directives including PIPELINE, DATAFLOW, and UNROLL, to name a few. These are purely related to HLS programming, and are covered in the [Xilinx documentation](#4).

## Data Types for RFNoC 
The [RFNoC Spec](#2) section 4.2.2 covers the available data types for the Data-Plane interface. The default is *sc16*: complex int16, representing IQ samples. We need to ensure that the samples make their way to the HLS module algorithm correctly, and are sent out correctly. Fortunately a combination of C++ standard library and Vitis HLS libraries provides user friendly methods for this. 

First, we cover using only standard library types, which is straight forward. We use a typedef keyword to define what data is in a 32-bit AXIS transaction:
```cpp
#include "hls_stream.h"
#include <complex>

typedef std::complex<short int> axis_data;
typedef hls::axis<axis_data, 0, 0, 0> axis_cplx;
```
The complex<short int> perfectly represents the data on the AXIS interface. Standard arithmetic operations can be done on this data. However, there is a downside to only using the standard library: arthimetic operations use the wrap arround overflow method. Consider a 16-bit signed integer of 31000. If we multiply this by 2, we would expect that the 16-bits would be saturated to 32767. However using the standard library like above, the result would *wrap arround* and produce XXX FILL LATER.

Using the Vitis HLS libraries gives us more explicit control over integer overflow behavior. Consider the above implemented with the *ap_fixed* type:
```cpp
#include <ap_axi_sdata.h>
#include <hls_stream.h>
#include <complex>
#include <ap_fixed.h>

/*
define int16 type as a 16 bit ap_fixed:
	*all 16 bits above decimal point
	*Round to zero quantization mode (doesnot matter for integer)
	*Saturation for overflow mode
*/
typedef ap_fixed<16,16,AP_RND_ZERO,AP_SAT> int16;
typedef std::complex<int16> sc16;
typedef hls::axis<sc16,0,0,0> axis_packet;
```

Using ap_fixed, we can define a new type of int16 that has all bits set to above the decimal place (an integer), and it saturated in during integer overflow. This type is convienient, because ap_fixed types can be used in arithmetic regardless of the number of bits right of the decimal place. For example, an operation like below is perfectly legal:
```cpp
typedef ap_fixed<16,16,AP_RND_ZERO,AP_SAT> int16;
typedef ap_fixed<10, 5> fixed_decimal;

void main(...){
   int16 myInt = 10;
   fixed_decimal myDecimal = 7.128;

   int16 result = myInt * myDecimal;
}
```
Xilinx covers many examples of using the ap_fixed type, and it has many benefits for operating on data.

## Propagating LAST, READY, and VALID Signals
In the derived requirements we have given ourselves, we stated that we must provide the proper AXIS handshake. The handshake is shown below:
![Screenshot from 2024-03-18 21-53-25](https://github.com/orangeguyrf/rfnoc-hls-examples/assets/163706579/e9290e19-7b82-4f2c-bf77-a01a0103887e)
The IQ values in this Wiki are delivered over the AXIS-PAYLOAD interface, and it needs to be handled accordingly. There are a plethora of AXIS examples in provided by Xilinx, and the cannonical form of using an AXIS stream handles the correct propagation of signals:
```cpp
typedef ap_fixed<16,16,AP_RND_ZERO,AP_SAT> int16;
typedef std::complex<int16> sc16;
typedef hls::axis<sc16,0,0,0> axis_packet;
void apply_gain(hls::stream<axis_packet>& inStream,
				hls::stream<axis_packet>& outStream)
{
	static int16 gain = 2;

	// declare temp inputs and read to them
	axis_packet in_temp;
	
	//canonical axis while loop
	do{
	inStream.read(in_temp);

	// declare output temp and perform multiplication
	axis_packet out_temp;
	out_temp.data = in_temp.data*gain;
	out_temp.last = in_temp.last;

	// write result to output streams
	outStream.write(out_temp);
	} while(!in_temp.last);
}
```
The above *do-while* loop can also be represented as a *while* loop, as long as the boolean condition remains *!in_stream.last*. For integration with RFNoC, we copy the LAST signal from the *in_temp* packet to the *out_temp* packet. This ensures that the final sample of the input, where LAST is raised, corresponds to the final sample of the output. The VALID and READY signals are automatically raised according to the behavior of the block inferred from the HLS compiler. There is no interaction at the C++ level for these signals. Notice also that we use *temporary* variables of the type in the hls::stream type. More on using AXIS data is covered in [Xilinx examples](#10).

## Registers on the HLS Module Interface
As stated in the requirements covering the CtrlPort interface, we need to be able to pass user register values to the HLS module. In Vitis HLS, a scalar on the top level function is synthesized to be an input/output/inout register, depending on the logic how the scalar is used. Consider an HLS module that applies gain to a stream of data using a value provided from *outside* the HLS module:
```cpp
void gain_hls(hls::stream<axis_packet>& inStream,
                          hls::stream<axis_packet>& outStream,
                          int16 gain
                          )
{
        #pragma HLS STABLE variable=gain
        #pragma HLS INTERFACE mode=ap_none port=gain

        // remove ap control ports since we only want axis ports
        #pragma HLS INTERFACE ap_ctrl_none port=return

        // set all ports to axis
        #pragma HLS INTERFACE mode=axis port = inStream
        #pragma HLS INTERFACE mode=axis port = outStream

        apply_gain(inStream, outStream, gain);
}
```
The above will synthesize to have the gain as an input (assume we only use it to in multiplation operation, and never write a new value in the C++). The gain input will also have no handshake associated with is (INTERFACE mode=ap_none). Armed with this, we can instantiate this module in an RFNoC Block using the generic user register read/write operation:

```verilog
  localparam REG_USER_ADDR    = 5'h10; // Address for example user register
  localparam REG_USER_DEFAULT = 0; // Default value for user register

  reg [31:0] reg_user = REG_USER_DEFAULT;

  always @(posedge ctrlport_clk) begin
    if (ctrlport_rst) begin
      reg_user = REG_USER_DEFAULT;
    end else begin
      // Default assignment
      m_ctrlport_resp_ack <= 0;

      // Read user register
      if (m_ctrlport_req_rd) begin // Read request
        case (m_ctrlport_req_addr)
          REG_USER_ADDR: begin
            m_ctrlport_resp_ack  <= 1;
            m_ctrlport_resp_data <= reg_user;
          end
        endcase
      end

      // Write user register
      if (m_ctrlport_req_wr) begin // Write requst
        case (m_ctrlport_req_addr)
          REG_USER_ADDR: begin
            m_ctrlport_resp_ack <= 1;
            reg_user            <= m_ctrlport_req_data[31:0];
          end
        endcase
      end
    end
  end

  gain_hls inst_gain_hls (
        .ap_clk                         (axis_data_clk),
        .ap_rst_n                       (~axis_data_rst),
        
        .inStream_TDATA                 (m_in_payload_tdata),
        .inStream_TVALID        	   (m_in_payload_tvalid),
        .inStream_TREADY        	   (m_in_payload_tready),
        .inStream_TLAST                 (m_in_payload_tlast),
        .inStream_TKEEP                 (m_in_payload_tkeep),
        
        .outStream_TDATA                (s_out_payload_tdata),
        .outStream_TVALID       	   (s_out_payload_tvalid),
        .outStream_TREADY       	   (s_out_payload_tready),
        .outStream_TLAST                (s_out_payload_tlast),
        .outStream_TKEEP                (s_out_payload_tkeep),
        
        .gain                           (reg_user)
);
```

The above demonstrates that it is fairly simple to pass an RFNoC register to the HLS module. Using this and a UHD API application, we could control the gain value directly from a host computer as desired!

# Case Study: AddSub RFNoC Block
UHD provides both the [HLS source code](#4) and the RFNoC [block implementation](#5) for the default addsub block. We review the implementation here, and take a look at how all the programming rules except for the register implementation are used in the addsub block.

## Reviewing the C++ HLS Code
Let us take a look at how each of the rules is used in the addsub source code.

First, we see that rule 3 is implemented to address the incoming IQ samples. In this case the short int method for handing the 16-bit IQ samples is used instead of ap_fixed. The axis_cplx wraps 32-bit complex short int structure into the AXIS packet type:

```cpp
#include "ap_axi_sdata.h"
#include "hls_stream.h"
#include <complex>

typedef std::complex<short int> axis_data;
typedef hls::axis<axis_data, 0, 0, 0> axis_cplx;
```
Next, we see that rule 1 and 2 is implemented to create the AXIS interfaces required for passing data in and out of the module:
```cpp
void addsub_hls(
    hls::stream<axis_cplx>& a,
    hls::stream<axis_cplx>& b,
    hls::stream<axis_cplx>& add,
    hls::stream<axis_cplx>& sub)
{
    // Remove ap ctrl ports (ap_start, ap_ready, ap_idle, etc) since we only
    // use the AXI-Stream ports.
    #pragma HLS INTERFACE ap_ctrl_none port = return

    // Set ports as AXI-Stream
    #pragma HLS INTERFACE axis port = sub
    #pragma HLS INTERFACE axis port = add
    #pragma HLS INTERFACE axis port = a
    #pragma HLS INTERFACE axis port = b
```
Rule 4 is implemented in the algorithm section. For both output streams (add and sub), the packet TLAST signal is propagated after the arithmetic is done. The addsub module represents a divergence from the cannonical form of the AXIS data handling. This section also demonstrates further that arithmetic on the complex short int data type is as expected, making it easy to deal with IQ samples:
```cpp
    // Read the next pair of AXI-stream inputs
    axis_cplx a_trans, b_trans;
    a.read(a_trans);
    b.read(b_trans);

    // Complex addition
    axis_cplx add_trans;
    add_trans.data = a_trans.data + b_trans.data;
    add_trans.last = a_trans.last;
    add.write(add_trans);

    // Complex subtraction
    axis_cplx sub_trans;
    sub_trans.data = a_trans.data - b_trans.data;
    sub_trans.last = a_trans.last;
    sub.write(sub_trans);
```

## Reviewing the RFNoC Block
The RFNoC block implementation matches the example in rule 5, where the integration of the HLS addsub module is simple with no additional user logic needed:

```verilog
      // Use the module generated through Vivado High-Level Synthesis (see
      // addsub_hls.cpp).
      addsub_hls addsub_hls_i (
        .ap_clk     (axis_data_clk),
        .ap_rst_n   (~axis_data_rst),
        .a_TDATA    (m_in_a_payload_tdata),
        .a_TVALID   (m_in_a_payload_tvalid),
        .a_TREADY   (m_in_a_payload_tready),
        .a_TLAST    (m_in_a_payload_tlast),
        .b_TDATA    (m_in_b_payload_tdata),
        .b_TVALID   (m_in_b_payload_tvalid),
        .b_TREADY   (m_in_b_payload_tready),
        .b_TLAST    (m_in_b_payload_tlast),
        .add_TDATA  (s_add_payload_tdata),
        .add_TVALID (s_add_payload_tvalid),
        .add_TREADY (s_add_payload_tready),
        .add_TLAST  (s_add_payload_tlast),
        .sub_TDATA  (s_sub_payload_tdata),
        .sub_TVALID (s_sub_payload_tvalid),
        .sub_TREADY (s_sub_payload_tready),
        .sub_TLAST  (s_sub_payload_tlast)
      );
```
We can also see that there are two payloads data streams for the input and output. This can be implemented in a custom RFNoC block by first editing the block description YAML file and running the rfnoc_create_verilog.py tool. An example of adding additional input or output streams is shown below using the addsub channel names and adding them in the data section of the YAML:
```yaml
data:
  fpga_iface: axis_pyld_ctxt
  clk_domain: ce
  inputs:
    in_a:
      num_ports: NUM_PORTS
      item_width: 32
      nipc: 1
      context_fifo_depth: 2
      payload_fifo_depth: 32
      format: sc16
      mdata_sig: ~
    in_b:
      num_ports: NUM_PORTS
      item_width: 32
      nipc: 1
      context_fifo_depth: 2
      payload_fifo_depth: 32
      format: sc16
      mdata_sig: ~
  outputs:
    add:
      num_ports: NUM_PORTS
      item_width: 32
      nipc: 1
      context_fifo_depth: 2
      payload_fifo_depth: 32
      format: sc16
      mdata_sig: ~
    sub:
      num_ports: NUM_PORTS
      item_width: 32
      nipc: 1
      context_fifo_depth: 2
      payload_fifo_depth: 32
      format: sc16
      mdata_sig: ~
```

# References
<a id="1">[1]</a>
Add hls introductory examples repo

<a id="2">[2]</a>
RF Network-on-Chip Specification v1.0.1, Ettus Research, (https://files.ettus.com/app_notes/RFNoC_Specification.pdf)

<a id="2">[2]</a>
AMBA AXI-Stream Protocol Specification v1.0, arm 2010, (https://developer.arm.com/documentation/ihi0051/latest/)

# Appendix A: USRP Devices
Note: if a device is not recognized, ensure it is installed during the Vivado ML Enterprise License installation.

| USRP | Device |
| ---- | ------ |
| E310_SG1 | zynq/xc7z020/clg484/-1 |
| E310_SG3 | zynq/xc7z020/clg484/-3 |
| E320 | zynq/xc7z045/ffg900/-3 |
| N300 | zynq/xc7z035/ffg900/-2 |
| N310 | zynq/xc7z100/ffg900/-2 |
| N320 | zynq/xc7z100/ffg900/-2 |
| X300 | kintex7/xc7k325t/ffg900/-2 |
| X310 | kintex7/xc7k410t/ffg900/-2 |
| X410 | zynquplusRFSOC/xczu28dr/ffvg1517/-1/e |



