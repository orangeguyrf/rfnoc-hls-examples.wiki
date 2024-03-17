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
The blocks directory contains the individual block description YAML file. If a new block was added, it would have its own independant description file. The YAML file is used in conjunction with the rfnoc_create_verilog.py script to overwrite the files generated in the fpga directory. The use of this tool will be covered in a later section.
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
The icores directory contains additional YAML files that describe the blocks on the FPGA image. If there were multiple custom blocks in the module, they would be added to the YAML file:L


# References