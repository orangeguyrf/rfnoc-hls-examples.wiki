In the previous section **Reviewing Creating a Custom RFNoC Block**, an hlsgainblock was created. We follow on with the new block and present a repeatable method of integrating HLS with the new block. We present adding an HLS project to the block folder, and the necessary additions to the Make file. We also connect it to past projects and current conventions when using Vitis HLS.

The HLS being successful with RFNoC heavily relies on proper implementation of "interfaces" on in the HLS module. We present rules for using the RFNoC AXI-Stream interface to operate on IQ data, and the ControlPort interface for reading and writing registers.

# Managing Project Directories
We begin the integration of HLS with some project directory organization. A new *hls-srcs* directory is added in the fpga directory:
```sh
~/rfdev/rfnoc-hlstutorial/rfnoc/fpga/rfnoc_block_hlsgainblock/hls-srcs
```
Using the Vitis HLS GUI, a project can be started in the hls-srcs directory. We do not need to worry about adding sources or testbench files yet. The device should be the device of the users target device, which can be derived from the Xilinx product ID listed in:
```sh
~/rfdev/fpga/usrp3/top/<device>/setup.sh
```
| Name Project | Skip Adding Sources | Use Correct Device (X310 Shown) |
| ------- | ------- | ------- |
|![Screenshot from 2024-03-18 18-27-51](https://github.com/orangeguyrf/rfnoc-hls-examples/assets/163706579/e7bfea2f-5374-4b1e-8c5b-6ce935115842)|![Screenshot from 2024-03-18 18-28-43](https://github.com/orangeguyrf/rfnoc-hls-examples/assets/163706579/1114fdae-e605-4f1f-8177-8c22db40072c)|![Screenshot from 2024-03-18 18-45-15](https://github.com/orangeguyrf/rfnoc-hls-examples/assets/163706579/9285e1de-acfb-4952-aa60-22321d3dc07b)|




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



