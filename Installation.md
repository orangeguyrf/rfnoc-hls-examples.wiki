# Prerequisites
## Installing RFNoC 4.0 Requirements
Refer to the [RFNoC 3.0 Getting Started Guide](#1) section on "Create the developement environment manually" for installing UHD 4.x. Use with the [RFNoC 4.0 Migration Guide](#2) which contains the explicit install directions. The dependencies references in this Wiki are derived from [Generation 3 USRP Build Documentation](#3). It is clear that the build information is spread across multiple files, so we can list out some simple instructions.


The convention of this Wiki is to install the versions of GNU Radio and UHD into the new directory /opt/gnuradio3.8-UHD4.x. This can be done with the following cmake command in each components build directory:

```sh
$: cmake -DCMAKE_INSTALL_PREFIX=/opt/gnuradio3.8-UHD4.4
```

Currently this Wiki uses the UHD 4.4 branch, because the Vitis HLS compiler cannot synthesize projects embedded into subdirectories of UHD versions > 4.4. In this wiki, all HLS projects and sources are encapsulated in the RFNoC module subdirectoy structure, and so we use UHD 4.4. The install order from the Migration Guide is:

1. Install Vivado 2021.1 (use 2021.1 due to [derived dependencies](#3)
2. Install Vivado patch AR76780 for Vivado 2021.1
2. Install UHD 4.1 (install prefix /opt/gnuradio3.8-UHD4.4)
3. Install GNU Radio 3.8 (install prefix /opt/gnuradio3.8-UHD4.4)
4. Install gr-ettus (install prefix /opt/gnuradio3.8-UHD4.4)

### Installing Patch AR76780 for Vivado 2021.1
The [patch and its instructions](#4) are straight forward. Download the archive and open the readme to see the instructions. If Vivado is installed in the default path (/opt/Xilinx/Vivado), the path to extract to is a new directory titled AR76780. The steps are as follows:

1. Make a new directory for the patch: 
```sh
$: mkdir /opt/Xilinx/Vivado/2021.1/patches/AR76780
```
2. Copy/extract the contents of the downloaded patch arcive:
```sh
$: unzip ~/Downloads/AR76780_Vivado_2021_1_preliminary_rev1.zip -d /opt/Xilinx/Vivado/2021.1/patches/AR76780
```

The patch will take effect automatically when running vivado tools.

## Installing Vitis HLS 2023.2 or Newer
The Vivado ML Enterprise license needed for use with the N and X series USRPs includes Vitis HLS. There is an option when downloading Vivado 2021.1 to install Vitis HLS 2021.1, however this version of Vitis does not have the up to date HLS compiler. Since the Enterprise license includes new versions which follow the [AMD User Guide](#5) and [examples](#6), we need to install Vitis HLS 2023.2 (or newer). The 2023.2 compiler contains extensive new features and updates to synthesizing Task Parallelism Library (TPL) programming models. This allows for parallelizing adaptation algorithms, for example an LMS filter, in Dataflow regions. The 2021.1 version does not have these features, and there is no reason to exclude them.

Installing the 2023.2 version is done by downloading the [FPGA Unified Installer](#7) and installing to the default /opt/Xilinx/ path

# Setting Up Development Environment
Using custom install locations requires that the $PATH variable is set correctly. We want to be able to call RFNoC functions that will help later on, such as “rfnocmodtool”, and the cmake and make commands that will be used during development will need to know the location of the include files and libraries. We also want to setup and RFNoC development directory that contains a clone of the UHD version that was installed (for the FPGA images and utilities), and that will serve as a basis for RFNoC block development and deployment. An example of such a setup that is used in this Wiki is:

```sh
$ mkdir ~/rfdev
$ cp -r ~/workarea/uhd/* ~/rfdev
```
Now that the prerequisites are installed and the rfdev folder is setup, we need to add useful PATH information to ~/.bashrc:

```sh
# ------------------ RFNoC settings --------------------
UHDVER=4.4
LOCALPREFIX=/opt/gnuradio3.8-UHD$UHDVER
REPOPREFIX=~/rfdev/

export PATH=$PATH:$LOCALPREFIX:$LOCALPREFIX/bin
export LD_LOAD_LIBRARY=$LOCALPREFIX/lib:$LD_LOAD_LIBRARY
export LD_LIBRARY_PATH=$LOCALPREFIX/lib:$LD_LIBRARY_PATH
export PYTHONPATH=$LOCALPREFIX/lib/python3.10/site-packages:$PYTHONPATH
export PYTHONPATH=$LOCALPREFIX/lib/python3/dist-packages:$PYTHONPATH
export PKG_CONFIG_PATH=$LOCALPREFIX/lib/pkgconfig:$PKG_CONFIG_PATH
export UHD_RFNOC_DIR=$LOCALPREFIX/share/uhd/rfnoc/
export UHD_IMAGES_DIR=$LOCALPREFIX/share/uhd/images
export UHD_FPGA_DIR=$REPOPREFIX/fpga
export UHD_REPO_DIR=$REPOPREFIX
export ETTUS_LIBRARIES=$LOCALPREFIX/lib
export ETTUS_INCLUDE_DIRS=$LOCALPREFIX/include

# -------------------- Xilinx settings ---------------------------------
export PATH=$PATH:/opt/Xilinx/Vitis_HLS/2023.2/bin/
export PATH=$PATH:/opt/Xilinx/Vivado/2021.1/bin/
alias vitis='/opt/Xilinx/Vitis_HLS/2023.2/bin/vitis_hls'
```

If multiple UHD versions are installed, a user can switch between them with the $UHDVER variable. Note that the rfdev directory needs to contain the proper version.

# References
<a id="1">[1]</a>
Getting Started with RFNoC Developement, Ettus Research AN-823 (https://kb.ettus.com/Getting_Started_with_RFNoC_Development)

<a id="2">[2]</a>
RFNoC 4 Migration Guide, Ettus Research (https://kb.ettus.com/RFNoC_4_Migration_Guide)

<a id="3">[3]</a>
Generation 3 USRP Build Documentation, Ettus Research (https://files.ettus.com/manual/md_usrp3_build_instructions.html)

<a id="4">[4]</a>
Xilinx Article 00003982, Xilinx, Inc. 21 April 2022 (https://support.xilinx.com/s/article/76780?language=en_US)

<a id="5">[5]</a>
Vitis High-Level Synthesis User Guide, AMD UG1399 (https://docs.amd.com/r/en-US/ug1399-vitis-hls/Introduction)

<a id="6">[6]</a>
Tutorials and Examples, AMD UG1399 (https://docs.amd.com/r/en-US/ug1399-vitis-hls/Tutorials-and-Examples)

<a id="7">[7]</a>
Vitis Downloads, AMD (https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vitis.html)