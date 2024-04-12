Overview of various timing details.

# MMCM input period specifications

Generally, slowing an FPGA design's clock down doesn't cause serious problems because they're designed for zero hold, so slowing the input clock down just gains you setup slack. However, an important note is that the MMCM/PLLs inside FPGAs have a *limited VCO range* and so they __cannot__ just take a much slower clock and Just Work.

In addition both the PLL and MMCM have minimum input clock frequencies period, so there are 2 constraints to consider. Obviously there's also a max input clock but it's psycho high so that doesn't usually matter.

The specs are generally in the DC and AC Switching Characteristics portion of the datasheet but I think they're universal between families:

* 7 series MMCM: Min clock 10 MHz, min VCO 600 MHz, max VCO 1200/1440/1600 depending on speed grade
* 7 series PLL: Min clock 19 MHz, min VCO 800 MHz, max VCO 1600/1866/2133 depending on speed grade
* Ultrascale+ MMCM: 10 MHz min, VCOs 800-1600 MHz regardless of grade
* Ultrascale+ PLL: 70 MHz min, VCOs 750-1500 MHz regardless of grade

Figuring out the VCO frequency directly from the MMCM device instantiation is just:

```
VCO = clock input freq * CLKFBOUT_MULT_F / DIVCLK_DIVIDE
```
