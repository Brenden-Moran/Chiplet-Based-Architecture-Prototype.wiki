# MIG - Memory Interface Generator
The MIG can be used to add DDR support for your FPGA, for the MIG to work you need:

* An FPGA with a DDR ram chip
* Vivado to know what board you have

Once these are met you can simply add the MIG and DDR output to your block diagram. Configuration of the MIG should be mostly fine as is. You must run through the MIG configuration at least once for it to work. While running the configuration be sure to check for obvious problems like the clock it expects not being the same frequency as your main clock.