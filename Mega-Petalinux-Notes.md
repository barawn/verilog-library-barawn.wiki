# Petalinux Notes

Petalinux is __just__ a tad bit underdocumented, so this notes page is an unorganized "WTF is going on" list.

## ZynqMP pinctrl device tree bindings

Device tree bindings for Zynq Ultrascale (zynqmp) pinctrl are totally bizarre. To select a "pin group" that a function corresponds to you need to dig through the PMU firmware for the definitions here:

https://github.com/Xilinx/arm-trusted-firmware/blob/master/plat/xilinx/zynqmp/pm_service/pm_api_pinctrl.c

So if I2C1 is on MIO16/17, we find PINCTRL_PIN_16/17 and find that it's labelled as PINCTRL_GRP_I2C1_4, so it's i2c1_4_grp in the device tree.

## Pinctrl syntax errors

The syntax for the pinctrl stuff is here:

https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18842152/ZynqMP+Linux+Pin+Controller+Driver

but you **have to include the header** which is not shown here, or else the DTC will fail to build at apparently random lines with syntax errors.

```
#include <dt-bindings/pinctrl/pinctrl-zynqmp.h>
```

This is shown in the example of the "xlnx,zynqmp-pinctrl.yaml" file but I haven't seen it elsewhere.