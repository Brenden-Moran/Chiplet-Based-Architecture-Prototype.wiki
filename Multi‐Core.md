# Adding Another Core
Add another microblaze V to your block diagram and configure it as desired. A good practice is to set each core to have a different hardware thread ID which can be changed under advanced settings, interrupts and reset, mhartid. This special register can be used to identify a core in software. On the same page edit the reset vector for the each CPU will need a different reset vector far enough apart to not interfere with each other. Next run auto connect and build the bitstream.

## Additional Notes
* you can have both CPUs reset to the same vector so long as at that vector you have some mechanism to identify the core and send it elsewhere. With this method however it becomes more tedious to load ELFs as you have to specify where they need to be loaded in Vitis.

## Configuration Tree

* Microblaze Configuration
    * Advanced Settings
        * Interrupts and Reset
            * mhartid
            * reset vector

## Cache Coherency
Cache coherency is highly recommend for multi-core projects. Without it you will have to manually flush and invalidate cache to communicate between the cores. Cache coherency requires specific options to be enabled and disable to work, check the microblaze documentation for the specific requirements. Although cache coherency makes multi-core programming easier some FPGAs do not support it.

# Multi-Core in Vitis
Each core will need its own project in vitis. Vitis will only allow one core to be added to a platform on creation so you will have to add the other in the configuration after creation. Next you can now create core specific applications and launch them together by editing one of the applications launch.json to include all platform ELFs.

## Non-Cache Coherency Communicatoin
Without cache coherency you will have to invalidate or flush memory ranges to pull or send to RAM. this is done with these functions:

     `Xil_DCacheInvalidateRange(UINTPTR ptr, int bytes); // before ram read`
     `Xil_DCacheFlushRange(UINTPTR ptr, int bytes); // after ram write`
