NOTE: SSH login info (for the lab BBB) can be found on the acoustics page of the URC's wiki site.

# Navigation
User's guides
* [ADC.py](https://github.com/ncsurobotics/acoustics/wiki/Acoustics-Users-Guide)  
* [PRU Documentation Reading Guide](https://github.com/ncsurobotics/acoustics/wiki/PRU-Documentation-Reading-Guide)

Testing
* [First Test](http://54.186.79.139/wordpress/beaglebone-black-underwater-acoustics-system-part-1/)

# BBB System Resources
General resources
* [BBB System Reference Manual (Rev. C.1)](https://cdn.sparkfun.com/datasheets/Dev/Beagle/BBB_SRM_C.pdf)
* [AM3358 Product page](http://www.ti.com/product/am3358)
  * [AM335x Technical Reference Manual (Rev. L)](http://www.ti.com/lit/pdf/spruh73)
  * [AM335x Wiki Page](http://processors.wiki.ti.com/index.php/Sitara_AM335x_Portal)
* [Guide to the UNIX file system](http://www.pathname.com/fhs/).
* [BBB Expansion Header Interface Documentation](https://github.com/derekmolloy/boneDeviceTree/tree/master/docs): [P8](https://github.com/derekmolloy/boneDeviceTree/blob/master/docs/BeagleboneBlackP8HeaderTable.pdf?raw=true) and [P9](https://github.com/derekmolloy/boneDeviceTree/blob/master/docs/BeagleboneBlackP9HeaderTable.pdf?raw=true).

PRUSS-ICSS
* [TI Supported PRU Wiki Page](http://processors.wiki.ti.com/index.php/Category:PRU)
  * [PRUSS User Guide/Wiki](http://processors.wiki.ti.com/index.php/Programmable_Realtime_Unit)
  * [PRU Assembly Wiki](http://processors.wiki.ti.com/index.php/Programmable_Realtime_Unit_Software_Development)
  * [PRU Linux Application Loader Software Description](http://processors.wiki.ti.com/index.php/PRU_Linux_Application_Loader)
* [am335x PRU Reference Guide](https://github.com/beagleboard/am335x_pru_package/blob/master/am335xPruReferenceGuide.pdf?raw=true)
* [PRU System Overview Power Point](http://processors.wiki.ti.com/images/1/18/PRUSS_Training_Slides.pdf)

PRU Libraries
* [Libpruio](http://users.freebasic-portal.de/tjf/Projekte/libpruio/doc/html/index.html)
* [Universal Device Tree](https://github.com/cdsteinkuehler/beaglebone-universal-io)

Tutorials
* GPIO: [1](https://github.com/ncsurobotics/acoustics/wiki/Beaglebone-Black-GPIO-Using-SysFS),
* PWM: [1](https://www.youtube.com/watch?v=CceitHWEaKU), [2](http://kilobaser.com/blog/2014-07-15-beaglebone-black-gpios),
* Device Tree Overlay: [1](http://elinux.org/EBC_Exercise_11a_Device_Trees),
* PRUSS: [HelloWorld](http://mythopoeic.org/bbb-pru-minimal/)
* UART: [1](http://hipstercircuits.com/enable-serialuarttty-on-beaglebone-black/), [2](http://blog.pignology.net/2013/05/getting-uart2-devttyo1-working-on.html)
* devmem2: [tutorial](http://dumb-looks-free.blogspot.com/2014/06/beaglebone-black-bbb-setting-gpio-pins.html). [source](http://www.lartmaker.nl/lartware/port/devmem2.c).

Linux Software
* [BBB Linux Kernel](https://github.com/beagleboard/linux)

Altium Design
* [Altium 3D model editing](https://www.youtube.com/watch?v=xZMYsAZkSa8)


# Hardware Design resources
* [Oshpark design rules](https://oshpark.com/guidelines).
* [Advanced circuits design rules](http://ecee.colorado.edu/~ecen4610/wiki/index.php/Advanced_Circuits_Specifications)
* [Manipulating Drill Files](http://www.reddit.com/r/electronics/comments/2rowxa/combining_kicad_drill_files_for_osh_park/)
* [http://www.retinatronics.com/manufacturing-pcbs-with-osh-park/](Altium -> OSH PARK drill files )
* [How to compile gerbers in altium](https://www.youtube.com/watch?v=1blle3X5Xvk)

# Troubleshooting
###[SSH]: RSA host key for 192.168.7.2 has changed and you have requested strict checking. Host key verification failed.
You got a new beaglebone, and this message shows up when you try to ssh into root@192.168.7.2. This tutorial shows how to get around that -> [http://mybeagleboneblackfindings.blogspot.com/](http://mybeagleboneblackfindings.blogspot.com/)

###After reboot, trying to ssh in the beaglebone results in failure. ssh -p 22054 root@<IP-Addr>... ssh: connect to host <IP-Addr> port 22054: Connection refused

Not exactly sure what causes this. [This post](https://groups.google.com/forum/#!topic/beagleboard/6liMciMFC6A) give a fix though.

###"echo: write error: File exists"

This shows up whenever you/code tries to load any of the universal-BBB device tree overlays, but fails. One immediate cause of this failure is forgetting to disable the HDMI control as instructed in the project README in the root directory. The user should review these instructions, mount uEnv again, and verify that he has uncommented the correct line of code to disable the HDMI device. Please, be careful **not** to also disable the eMMC by mistake.

###Segmentation faults  
getting...

    ...
    AM33XX
    File bin/init0.bin open failed
    Segmentation fault


...means that the pru's .bin files haven't been compiled yet :(. Simply navigate to the <project_root>/pinger_finder/bbb/pru folder and run a "make all"

    ...
    root@beaglebone:~/projects/acoustics/pinger_finder/bbb/pru# make clean

review the generated text from pasm, the compiler. If all messages here say "0 Error(s), 0 Warning(s)", you know you're good to go, and the segmentation fault error shouldn't show up again. Otherwise, there's probably an error in the pru code preventing it from compiling, which must be fixed, else the problem may persist.

###Pins not modifyable
if you see something like

    ...
    Pin is not modifyable: P8_27 lcd_vsync
    Pin is not modifyable: P8_28 lcd_pclk
    Pin is not modifyable: P8_29 lcd_hsync
    Pin is not modifyable: P8_39 lcd_data6
    Pin is not modifyable: P8_40 lcd_data7
    Pin is not modifyable: P8_41 lcd_data4
    Pin is not modifyable: P8_42 lcd_data5
    Pin is not modifyable: P8_43 lcd_data2
    Pin is not modifyable: P8_44 lcd_data3
    Pin is not modifyable: P8_45 lcd_data0
    Pin is not modifyable: P8_46 lcd_data1

config-pin is thinks the HDMI cape is still active. One suggestion is load the correct cape: cape-univ-hdmi

    ...
    config-pin overlay cape-univ-hdmi

If that doesn't work, the other suggestion is to reinstall cdsteinkuehler's beaglebone-universal-io with the latest version, ensuring that "config-pin" get's overwritten with the latest version. It has been seen in the past that somehow we were running a version of config-pin predating 10/31/2014 even though the program was installed on the lab BBB in summer 2015. That old version predated anything having to do with accessing HDMI pins, so it was like HDMI pin control wasn't even supported. It's also important to check the path:

    root@beaglebone:~/Installs/beaglebone-universal-io# make install
    Installing file: cape-universal-00A0.dtbo
    cp cape-universal-00A0.dtbo /lib/firmware/cape-universal-00A0.dtbo
    Installing file: cape-universala-00A0.dtbo
    ...
    Installing config-pin utility
    cp config-pin /usr/bin/
    chmod +x /usr/bin/config-pin
    root@beaglebone:~/Installs/beaglebone-universal-io# which config-pin
    /usr/local/bin/config-pin
    root@beaglebone:~/Installs/beaglebone-universal-io# rm /usr/local/bin/config-pin 
    root@beaglebone:~/Installs/beaglebone-universal-io# which config-pin 
    /usr/bin/config-pin


In our case, we can see that even though the newest version installs the config-pin utility in /usr/bin/, a previous install left a config-pin utility in /usr/local/bin/, which has greater precedence by default on the BBB. We simply deleted the config-pin in /usr/local/bin.

###led_aging!!!
You try to use apt-get to install something for the first time, and you get:

    insserv: Starting led_aging.sh depends on rc.local and therefore on system facility `$all' which can not be true!
    insserv: Starting led_aging.sh depends on rc.local and therefore on system facility `$all' which can not be true!
    insserv: Starting led_aging.sh depends on rc.local and therefore on system facility `$all' which can not be true!
    insserv: Starting led_aging.sh depends on rc.local and therefore on system facility `$all' which can not be true!
    insserv: Starting led_aging.sh depends on rc.local and therefore on system facility `$all' which can not be true!
    insserv: Starting led_aging.sh depends on rc.local and therefore on system facility `$all' which can not be true!
    insserv: Starting led_aging.sh depends on rc.local and therefore on system facility `$all' which can not be true!

Apparently, this is a problem you get on the new rev-C boards. A solution for this is found [here](https://groups.google.com/forum/#!topic/beagleboard/LPjCn4LEY2I).