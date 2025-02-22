# Gigabit Transceivers

## "Full/Quarter/Half/Octal/Hex" rate

Xilinx throws these terms around in places (mainly eye scan) but never actually defines them. They're the ratio of the PLL clock to the data rate - equivalent to the RXOUT_DIV pins or RXRATE attributes. Divide by 1 = full rate, divide by 2 = half rate, etc. In the eye scan, you're slewing the PLL when you move the horizontal offset, so if you want to move a full unit interval (UI) you need to know how many PLL clocks correspond to a UI.

## Manual eyescans

https://adaptivesupport.amd.com/s/article/67295?language=en_US

Note that the section on ES_SDATA_MASK in that article is just wrong: see p.224 in UG576, except be careful since their "Verilog bit lists" are wrong in that document: when they say ``80'b1`` they mean ``{80{1'b1}}``. The example they're giving is for 40-bit data on an UltraScale device. For 40-bit data (32-bit output words/8b10b encoding) on an UltraScale+ device, it would be ``{80{1'b1}}, {40{1'b0}}, {40{1'b1}}``. It's a **data mask**, if you have 32 bit data you should only have 32 zeros in the entire ES_SDATA_MASK word.

## The TL;DR procedure for US+

``RMW`` means read-modify-write: read the DRP register, modify the bits you want, then write it back.

1. Write 0x304 to 0x3C (Eyescan control reg)
2. (in progress)