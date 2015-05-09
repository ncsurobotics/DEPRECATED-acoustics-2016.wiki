Documentation on PRU can be a convoluted mess sometimes. Although this is maybe for good reason since functionality of the PRU is quite diverse, and it's worth knowing intricate details of the system. However, we can make things easier by streamlining a couple links.  

**OCP**  
* ([AM33xx TRM, p199](http://www.ti.com/lit/ug/spruh73l/spruh73l.pdf#page=199)) Figure 4-1 shows how OCP tends to connect all elements of the PRU-ICSS to everything on the beaglebone.
* ([AM33xx, p206](http://www.ti.com/lit/ug/spruh73l/spruh73l.pdf#page=206)) This page has a few words about OCP. The entire section of 4.3 is pretty interesting. General takeaway here is
 * The PRU-ICSS can access the external memory map via the OCP master port, starting address being 0x0008_0000. In other words, the following pru instruction will read data from system memory:

    MOV  R4, 0x080000  
    LBBO R0,R4,0,4

 * To access external addresses between 0x0 - 0x07FFFF, you must enable the -0x080000 offset feature via that CFG stuff.

* ([AM33xx TRM, p209](http://www.ti.com/lit/ug/spruh73l/spruh73l.pdf#page=209)) Table 4-9 shows all config offsets. It also goes to show that the LBCO/SBCO instruction allows you to directly load/write from memory off a literal, rather than a register containing a literal.
* ([AM33xx TRM,  p427](http://www.ti.com/lit/ug/spruh73l/spruh73l.pdf#page=427)) Table 4-207 shows the location of the syscfg register, where you might go that enable OCP for the PRUs.
* ([AM33xx TRM, p429](http://www.ti.com/lit/ug/spruh73l/spruh73l.pdf#page=429)) Figure 4-202 and Table 4-209 actually describes the syscfg register.  

There's lot's of other things that use OCP that documentation goes into detail about, but ultimately, the only way the OCP plays in to acoustics code is the enabling that is done at the beginning of all pru assembly code.

    LBCO r0, C4, 4, 4       // Load SYSCFG register to r0
    CLR  r0, r0, 4	    // Clear bit 4. Essentially clears SYSCFG["OCP_ACTIVELOW"]
    SBCO r0, C4, 4, 4       // Writes change to SYSCFG register

* For the record, [here's some data on read times for the PRU-ICSS](https://groups.google.com/forum/#!topic/beagleboard/6tZfe7kBEOw).
* ([AM33xx TRM, p1468](http://www.ti.com/lit/ug/spruh73l/spruh73l.pdf#page=1468)) Section 10 of the TRM has info discerning the L3 data path against the L4 data path.

**PASM**  
* ([PRU wiki, PASM](http://processors.wiki.ti.com/index.php/PASM_Tool)) Especially useful if you're trying to understand how compiling pasm code works.

**Industrial Ethernet Peripheral (IEP)**  
Since acoustics doesn't use anything from this peripheral, we'll just concern ourselves with figuring out what it is.
* ([AM33xx TRM, p199](http://www.ti.com/lit/ug/spruh73l/spruh73l.pdf#page=199)) Figure 4-1 shows that the IEP is something internal to the PRU-ICSS.
* ([AM33xx TRM, p200](http://www.ti.com/lit/ug/spruh73l/spruh73l.pdf#page=200)) Summary page of all PRU features. There's a little blurb about the IEP in there.
* ([AM33xx TRM, p232](http://www.ti.com/lit/ug/spruh73l/spruh73l.pdf#page=232)) Summarizes all features of the IEP.