# MIG - Memory Interface Generator
The MIG can be used to add DDR support for your FPGA, for the MIG to work you need:
* An FPGA with a DDR ram chip
* Vivado to know what board you have

    Once these are met you can simply add the MIG and DDR output to your block diagram. Configuration of the MIG should be mostly fine as is. Be sure to run through the MIG configuration at least once and make sure the clock it expects is the same frequency as your main clock.