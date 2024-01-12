# MTS notes

Documentation on MTS is spread over a bunch of different places, so this is an attempt to make things clearer, both for
specific boards themselves with complications (ZCU111, RFSoC4x2/RFSoC2x2, HTG-ZRF-HH) and Xilinx devices.

# Xilinx MTS Notes

[Xilinx MTS article](https://support.xilinx.com/s/article/1071111?language=en_US)

# Specific Board Notes

## HTG-ZRF-HH/RFSoC2x2 (LMK04832)

The LMK04832 has a specific "SYSREF" output path that needs to be properly enabled to actually get SYSREF working.
You need to use the SYSREF path because the LMK04832 groups outputs by 2, so if you use the clock path,
clk0/1, 2/3, 4/5, etc. all have to have the same configuration. The SYSREF path allows them to be different.

In addition, the SYSREF path also has a larger divider range than the normal clock path. So, for instance, for the
HTG-ZRF-HH you can use a 3072 MHz VCO1, generate a 1.5 MHz SYSREF (divide by 2048), output a 12 MHz clock (divide by 256)
to the FPGA, and output 192 MHz to the PLLs, running at 9 GHz with a divide by 46.875 to lock and 24 to get 375 MHz.
This obviously requires using the SYNC outputs to synchronize the PLLs as well.

In TICS Pro, you need to go to the "SYNC/SYSREF" page and make sure the "SYSREF Distribution Path" (output of SYSREF_MUX)
is "SYSREF continuous," and you also need to make sure SYSREF_PD and SYSREF_GBL_PD are both __unchecked__. Then,
you can go to "Clock Outputs" and change the selected clock to SYSREF instead of "Device Clock."

You can change SYSREF Divider on either the SYNC or SYSREF page.