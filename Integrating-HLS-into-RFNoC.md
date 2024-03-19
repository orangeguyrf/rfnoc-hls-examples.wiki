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
When the project is open in the Vitis HLS GUI, new sources and testbench files can be added by right clicking their respective folders in the explorer panel. We generate the source and testbench in the *hls-srcs/<project>/* directory, outside the projects *solution1* directory. This is so the solution and its settings could be reinitialized if desired, without losing the files. This follows the convention of [other HLS tutorial projects](#10).

## Writing a TCL Script to Synthesize the Project
Once a project is setup, the HLS workflow follows a familiar pattern:
1. Make edits to C++ source file
2. Run C Simulation
3. Run C Synthesis
4. Optional - run cosimulation

Steps 2-4 are can be done with the Vitis HLS GUI, but they can also be done using a TCL script, so a user could move repetitive steps out of the Vitis HLS GUI if desired. An example TCL script for this project is derived from similarly from [convention](#10), and stored in the hls-srcs directory as *run_hls.tcl*:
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






# Adding HLS to the Makefile Sources

# Deriving HLS Requirements from RFNoC Spec

# Rules for RFNoC-HLS Integration

# References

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



