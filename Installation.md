# Prerequisites
## UHD, GNU Radio, and gr-ettus
Refer to the [RFNoC 3.0 Getting Started Guide](#1) section on "Create the developement environment manually" for installing UHD 4.x. Use with the [RFNoC 4.0 Migration Guide](#2) which contains the explicit dependencies and install directions. Currently this Wiki uses the UHD 4.4 branch, because the Vitis HLS compiler cannot synthesize projects embedded into subdirectories of UHD versions > 4.4. In this wiki, all HLS projects and sources are encapsulated in the RFNoC module subdirectoy structure, and so we use UHD 4.4.

The convention of this Wiki is to install the versions of GNU Radio and UHD into the new directory /opt/gnuradio3.8-UHD4.x. This can be done with the following cmake command in each components build directory:

```sh
$: cmake -DCMAKE_INSTALL_PREFIX=/opt/gnuradio3.8-UHD4.4
```

and the [RFNoC 4.0 Getting Started Guide](#2) in the UHD and USRP Manual for building and installing UHD 4.x



# References
<a id="1">[1]</a>
Getting Started with RFNoC Developement, Ettus Research AN-823 (https://kb.ettus.com/Getting_Started_with_RFNoC_Development)

<a id="2">[2]</a>
RFNoC 4 Migration Guide, Ettus Research (https://kb.ettus.com/RFNoC_4_Migration_Guide)