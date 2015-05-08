Documentation on PRU can be a convoluted mess sometimes. Although this is maybe for good reason since functionality of the PRU is quite diverse, and it's worth knowing intricate details of the system. However, we can make things easier by streamlining a couple links.  

**OCP**  
Tip: Go to the AM33xx processor datasheet, and ctrl-f "OCP".  
* ([AM33xx TRM, p199](http://www.ti.com/lit/ug/spruh73l/spruh73l.pdf#page=199)) Figure 4-1 shows how OCP tends to connect all elements of the PRU-ICSS to everything on the beaglebone.
* ([AM33xx TRM,  p427](http://www.ti.com/lit/ug/spruh73l/spruh73l.pdf#page=427)) Table 4-207 shows the location of the syscfg register.
* ([AM33xx TRM, p429](http://www.ti.com/lit/ug/spruh73l/spruh73l.pdf#page=429)) Figure 4-202 and Table 4-209 describe the syscfg register.  

This is why we "clear bit 4 in r0" in this code (below) that is at the top of every pru script in this repository.

    LBCO r0, C4, 4, 4       // Load Bytes Constant Offset (?)
    CLR  r0, r0, 4	        // Clear bit 4 in reg 0
    SBCO r0, C4, 4, 4       // Store Bytes Constant Offset

In other words, bit 4 in C4 enables/disables 

This is 