# Gigabit Transceivers

## "Full/Quarter/Half/Octal/Hex" rate

Xilinx throws these terms around in places (mainly eye scan) but never actually defines them. They're the ratio of the PLL clock to the data rate - equivalent to the RXOUT_DIV pins or RXRATE attributes. Divide by 1 = full rate, divide by 2 = half rate, etc. In the eye scan, you're slewing the PLL when you move the horizontal offset, so if you want to move a full unit interval (UI) you need to know how many PLL clocks correspond to a UI.

## Manual eyescans

https://adaptivesupport.amd.com/s/article/67295?language=en_US