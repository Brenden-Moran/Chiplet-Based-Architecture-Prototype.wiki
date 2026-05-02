# Adding Another Core
Add another microblaze V to your block diagram and configure it as desired. A good practice is to set each core to have a different hardware thread ID which can be changed under advanced settings, interrupts and reset, mhartid. This special register can be used to identify a core in software. On the same page edit the reset vector for the each CPU will need a different reset vector far enough apart to not interfere with each other. Next run auto connect and build the bitstream.

## Additional Notes
* you can have both CPUs reset to the same vector so long as at that vector you have some mechanism to identify the core using the mhartid and send it elsewhere. With this method however it becomes more tedious to load ELFs as you have to specify where they need to be loaded in Vitis.

### Core Identificaiton code
```c
#include <stdint.h>
uint32_t coreID() {
    uint32_t id;
    __asm__ volatile ("csrr %0, mhartid" : "=r" (id));
    return id;
}
```
## Configuration Tree

<img width="406" height="168" alt="image" src="https://github.com/user-attachments/assets/7a05af7b-af2c-4467-8871-5c9123184118" />

<img width="661" height="437" alt="image" src="https://github.com/user-attachments/assets/d04f45ad-f3b0-410f-9434-d63d55bf849c" />


## Cache Coherency
Cache coherency is highly recommend for multi-core projects using caches. Without it you will have to manually flush and invalidate cache to communicate between the cores. Cache coherency requires specific options to be enabled and disable to work, check the microblaze documentation for the specific requirements. Although cache coherency makes multi-core programming easier some FPGAs do not support it.

# Multi-Core in Vitis
Each core will need its own project in vitis. Vitis will only allow one core to be added to a platform on creation so you will have to add the other in the configuration after creation. 

<img width="370" height="161" alt="image" src="https://github.com/user-attachments/assets/6dfbf7ec-7ec0-429b-b050-ece2c7b803c2" />


Next you can now create core specific applications and launch them together by editing one of the applications launch.json to include all platform ELFs.

<img width="197" height="160" alt="image" src="https://github.com/user-attachments/assets/0ba225e1-707b-454e-a554-521c8ff43ee4" />
<img width="1133" height="221" alt="image" src="https://github.com/user-attachments/assets/1f6d75a4-0e38-4add-93f2-d3f45c6091c3" />


## Communication Without Coherency
Without cache coherency you will have to invalidate or flush memory ranges to pull or send to RAM for inter-core communication. This is necessary as the cache will only ever flush or invalidate when it has reason to. This occurs when data has been pushed out of cache due to lack of use or first time used since the start or a flush. To manually manage cache use the code below:

```c
#include "xil_cache.h"
Xil_DCacheInvalidateRange(address, length); // before ram read
Xil_DCacheFlushRange(address, length); // after ram write
```