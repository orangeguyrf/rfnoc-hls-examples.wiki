This section covers the use of RFNoC to build an FPGA image that implements a custom block. We provide an in depth review that parallels the [Getting Started Documentation](#1) and [RFNoC 4.0 Migration Guide](#2), and how to use the software tools provided by RFNoC. The module created in this section will be used in following HLS sections.

# Making a Custom RFNoC Block
## Making a New Module
RFNoC uses the rfnocmodtool (covered in section 4.2 of the [RFNoC Spec](#3)). Using the rfdev folder as a base folder, we can make a new "module":

```sh
~/rfdev$ rfnocmodtool newmod
Name of the new module: <YourModuleName>
```
We will name the module hlstutorial. A module can be thought of as a specific FPGA image. The rfnocmodtool can be used to generate multiple blocks, and the module connects these blocks to form the FPGA image and software integration. If a new FPGA image is desired, make a new module in the rfdev directory.

The modtool generated a new directory rfdev/rfnoc-hlstutorial/ that contains all the files for FPGA and software integration:
```sh
rfnoc-hlstutorial/
├── apps
├── cmake
│   └── Modules
├── docs
│   └── doxygen
│       ├── doxyxml
│       │   └── generated
│       └── other
├── examples
├── grc
├── include
│   └── hlstutorial
├── lib
├── python
├── rfnoc
│   ├── blocks
│   ├── fpga
│   └── icores
└── swig
```
## Adding a Custom Block to the Module
If we inspect the files in the rfnoc-hlstutorial directory, we see mostly cmake files, especially in the rfnoc subdirectory. This is because we need to "add" a new block using the mod tool. We enter the hlstutorial directory and make a new block, the hlsgainblock:

```sh
~/rfdev/rfnoc-hlstutorial$ rfnocmodtool add
RFNoC module name identified: hlstutorial
Enter name of block/code (without module name prefix): hlsgainblock
Block/code identifier: hlsgainblock
Enter valid argument list, including default arguments: 
Add Python QA code? [y/N] 
Add C++ QA code? [y/N] 
Block NoC ID (Hexadecimal): {YourNoCID}
Skip Block Controllers Generation? [UHD block ctrl files] [y/N] 
Skip Block interface files Generation? [GRC block ctrl files] [y/N] 
```
The modtool will generate the required verilog files and YAML files that are used when building the FPGA image:
```sh
Adding file 'lib/hlsgainblock_impl.h'...
Adding file 'lib/hlsgainblock_impl.cc'...
Adding file 'include/hlstutorial/hlsgainblock.h'...
Adding file 'include/hlstutorial/hlsgainblock_block_ctrl.hpp'...
Adding file 'lib/hlsgainblock_block_ctrl_impl.cpp'...
Editing swig/hlstutorial_swig.i...
Adding file 'grc/hlstutorial_hlsgainblock.block.yml'...
Editing grc/CMakeLists.txt...
Editing grc/hlstutorial.tree.yml
Adding file 'examples/hlsgainblock.grc'...
Adding file 'rfnoc/blocks/CMakeLists.txt'...
Adding file 'rfnoc/blocks/hlsgainblock.yml'...
Adding file 'rfnoc/fpga/CMakeLists.txt'...
Adding file 'rfnoc/fpga/Makefile.srcs'...
Adding file 'rfnoc/fpga/rfnoc_block_hlsgainblock/CMakeLists.txt'...
Adding file 'rfnoc/fpga/rfnoc_block_hlsgainblock/Makefile.srcs'...
Adding file 'rfnoc/fpga/rfnoc_block_hlsgainblock/Makefile'...
Adding file 'rfnoc/fpga/rfnoc_block_hlsgainblock/noc_shell_hlsgainblock.v'...
Adding file 'rfnoc/fpga/rfnoc_block_hlsgainblock/rfnoc_block_hlsgainblock.v'...
Adding file 'rfnoc/fpga/rfnoc_block_hlsgainblock/rfnoc_block_hlsgainblock_tb.sv'...
Adding file 'rfnoc/icores/CMakeLists.txt'...
Adding file 'rfnoc/icores/hlsgainblock_x310_rfnoc_image_core.yml'...
```
## Exploring RFNoC Block Directories
### rfnoc/blocks directory
The blocks directory contains the individual block description YAML file (covered in 4.2.2 of the [RFNoC Spec](#3)). If a new block was added, it would have its own independant description file. The YAML file is used in conjunction with the rfnoc_create_verilog.py script to overwrite the files generated in the fpga directory. The use of this tool will be covered in a later section.
The YAML file is shown below:
```sh
schema: rfnoc_modtool_args
module_name: hlsgainblock
version: "1.0"
rfnoc_version: "1.0"
chdr_width: 64
noc_id: 0x0011
makefile_srcs: "${fpga_lib_dir}/blocks/rfnoc_block_hlsgainblock/Makefile.srcs"

parameters:
  NUM_PORTS: 1

clocks:
  - name: rfnoc_chdr
    freq: "[]"
  - name: rfnoc_ctrl
    freq: "[]"
  - name: ce
    freq: "[]"

control:
  sw_iface: nocscript
  fpga_iface: ctrlport
  interface_direction: slave
  fifo_depth: 32
  clk_domain: ce
  ctrlport:
    byte_mode: False
    timed: False
    has_status: False

data:
  fpga_iface: axis_pyld_ctxt
  clk_domain: ce
  inputs:
    in:
      num_ports: NUM_PORTS
      item_width: 32
      nipc: 1
      context_fifo_depth: 2
      payload_fifo_depth: 32
      format: sc16
      mdata_sig: ~
  outputs:
    out:
      num_ports: NUM_PORTS
      item_width: 32
      nipc: 1
      context_fifo_depth: 2
      payload_fifo_depth: 32
      format: sc16
      mdata_sig: ~
```


### rfnoc/fpga directory
The fpga directory contains all of the verilog files needed for design. These are used during test benching individual blocks, and when the FPGA image is built. Each block generated by the modtool will have its own subdirectory, and have a noc_shell, rfnoc_block, and rfnoc_block testbench file. Much of the FPGA development happens in this directory, and it is here that we will embed the HLS source files.

### rfnoc/icores directory
The icores directory contains additional YAML files that describe the blocks on the FPGA image (covered in 4.3 of [RFNoC Spec](#3)). If there were multiple custom blocks in the module, they would be added to the YAML file:

```sh
# General parameters
# -----------------------------------------
schema: rfnoc_imagebuilder_args         # Identifier for the schema used to validate this file
copyright: ''                           # Copyright information used in file headers
license: 'SPDX-License-Identifier: LGPL-3.0-or-later' # License information used in file headers
version: '1.0'                          # File version
rfnoc_version: '1.0'                    # RFNoC protocol version
chdr_width: 64                          # Bit width of the CHDR bus for this image
device: 'x310'
default_target: 'X310_HG'

# A list of all stream endpoints in design
# ----------------------------------------
stream_endpoints:
  ep0:                       # Stream endpoint name
    ctrl: True                      # Endpoint passes control traffic
    data: True                      # Endpoint passes data traffic
    buff_size: 32768                # Ingress buffer size for data
  ep1:                       # Stream endpoint name
    ctrl: False                     # Endpoint passes control traffic
    data: True                      # Endpoint passes data traffic
    buff_size: 0                    # Ingress buffer size for data
  ep2:                       # Stream endpoint name
    ctrl: False                     # Endpoint passes control traffic
    data: True                      # Endpoint passes data traffic
    buff_size: 32768                # Ingress buffer size for data
  ep3:                       # Stream endpoint name
    ctrl: False                     # Endpoint passes control traffic
    data: True                      # Endpoint passes data traffic
    buff_size: 0                    # Ingress buffer size for data
  ep4:                       # Stream endpoint name
    ctrl: False                     # Endpoint passes control traffic
    data: True                      # Endpoint passes data traffic
    buff_size: 32768                # Ingress buffer size for data

# A list of all NoC blocks in design
# ----------------------------------
noc_blocks:
  duc0:                      # NoC block name
    block_desc: 'duc.yml'    # Block device descriptor file
    parameters:
      NUM_PORTS: 1
  ddc0:
    block_desc: 'ddc.yml'
    parameters:
      NUM_PORTS: 2
  radio0:
    block_desc: 'radio_2x64.yml'
  duc1:
    block_desc: 'duc.yml'
    parameters:
      NUM_PORTS: 1
  ddc1:
    block_desc: 'ddc.yml'
    parameters:
      NUM_PORTS: 2
  radio1:
    block_desc: 'radio_2x64.yml'
  hlsgainblock0:
    block_desc: 'hlsgainblock.yml'
    parameters:
      NUM_PORTS: 1

# A list of all static connections in design
# ------------------------------------------
# Format: A list of connection maps (list of key-value pairs) with the following keys
#         - srcblk  = Source block to connect
#         - srcport = Port on the source block to connect
#         - dstblk  = Destination block to connect
#         - dstport = Port on the destination block to connect
connections:
  # ep0 to radio0(0) - RFA TX
  - { srcblk: ep0,    srcport: out0,  dstblk: duc0,   dstport: in_0 }
  - { srcblk: duc0,   srcport: out_0, dstblk: radio0, dstport: in_0 }
  # radio0(0) to ep0 - RFA RX
  - { srcblk: radio0, srcport: out_0, dstblk: ddc0,   dstport: in_0 }
  - { srcblk: ddc0,   srcport: out_0, dstblk: ep0,    dstport: in0  }
  # radio0(1) to ep1 - RFA RX
  - { srcblk: radio0, srcport: out_1, dstblk: ddc0,   dstport: in_1 }
  - { srcblk: ddc0,   srcport: out_1, dstblk: ep1,    dstport: in0  }
  # ep2 to radio1(0) - RFB TX
  - { srcblk: ep2,    srcport: out0,  dstblk: duc1,   dstport: in_0 }
  - { srcblk: duc1,   srcport: out_0, dstblk: radio1, dstport: in_0 }
  # radio1(0) to ep2 - RFB RX
  - { srcblk: radio1, srcport: out_0, dstblk: ddc1,   dstport: in_0 }
  - { srcblk: ddc1,   srcport: out_0, dstblk: ep2,    dstport: in0  }
  # radio1(1) to ep3 - RFB RX
  - { srcblk: radio1, srcport: out_1, dstblk: ddc1,   dstport: in_1 }
  - { srcblk: ddc1,   srcport: out_1, dstblk: ep3,    dstport: in0  }
  # Custom block connection: ep4 to hlsgainblock0 and hlsgainblock0 to ep4
  - { srcblk: ep4, srcport: out0, dstblk: hlsgainblock0, dstport: in_0 }
  - { srcblk: hlsgainblock0, srcport: out_0, dstblk: ep4, dstport: in0 }
  # BSP Connections
  - { srcblk: radio0, srcport: ctrl_port, dstblk: _device_, dstport: ctrlport_radio0 }
  - { srcblk: radio1, srcport: ctrl_port, dstblk: _device_, dstport: ctrlport_radio1 }
  - { srcblk: _device_, srcport: x300_radio0, dstblk: radio0, dstport: x300_radio }
  - { srcblk: _device_, srcport: x300_radio1, dstblk: radio1, dstport: x300_radio }
  - { srcblk: _device_, srcport: time_keeper, dstblk: radio0, dstport: time_keeper }
  - { srcblk: _device_, srcport: time_keeper, dstblk: radio1, dstport: time_keeper }

# A list of all clock domain connections in design
# ------------------------------------------
# Format: A list of connection maps (list of key-value pairs) with the following keys
#         - srcblk  = Source block to connect (Always "_device"_)
#         - srcport = Clock domain on the source block to connect
#         - dstblk  = Destination block to connect
#         - dstport = Clock domain on the destination block to connect
clk_domains:
    - { srcblk: _device_, srcport: radio, dstblk: radio0, dstport: radio }
    - { srcblk: _device_, srcport: ce,    dstblk: ddc0,   dstport: ce    }
    - { srcblk: _device_, srcport: ce,    dstblk: duc0,   dstport: ce    }
    - { srcblk: _device_, srcport: radio, dstblk: radio1, dstport: radio }
    - { srcblk: _device_, srcport: ce,    dstblk: ddc1,   dstport: ce    }
    - { srcblk: _device_, srcport: ce,    dstblk: duc1,   dstport: ce    }
    - { srcblk: _device_, srcport: ce,    dstblk: hlsgainblock0, dstport: ce }
```
We can see that the hlsgainblock0 has been inserted into the FPGA image description file. If the FPGA image was generated now, the hlsgainblock0 would act as a simple boilerplate passthrough!

# References