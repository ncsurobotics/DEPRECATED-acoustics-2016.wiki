It help to have some basic familiarity with the BBB file structure while reading this guide. If you have trouble keeping up with which folders to navigate to, and/or write data to, refer to $THIS_PAGE.

# Resouces
General resources
* [BBB System Reference Manual (Rev. C.1)](https://cdn.sparkfun.com/datasheets/Dev/Beagle/BBB_SRM_C.pdf)
* [AM335x Technical Reference Manual](http://www.ti.com/lit/ug/spruh73k/spruh73k.pdf)

Tutorials
* GPIO: 

# Beaglebone Black Control Reference
BBB GPIO is typically controled within the /sys/class/gpio/ directory. For instance, when I want to do something withy the GPIO pins the first thing I might do is check the GPIO for any active pins:

    root@beaglebone:~# export GPIO=/sys/class/gpio/
    root@beaglebone:~# ls $GPIO -l
    total 0
    --w------- 1 root root 4096 Jan  1  2000 export
    lrwxrwxrwx 1 root root    0 Jan  1  2000 gpiochip0 -> ../../devices/virtual/gpio/gpiochip0
    lrwxrwxrwx 1 root root    0 Jan  1  2000 gpiochip32 -> ../../devices/virtual/gpio/gpiochip32
    lrwxrwxrwx 1 root root    0 Jan  1  2000 gpiochip64 -> ../../devices/virtual/gpio/gpiochip64
    lrwxrwxrwx 1 root root    0 Jan  1  2000 gpiochip96 -> ../../devices/virtual/gpio/gpiochip96
    --w------- 1 root root 4096 Jan  1  2000 unexport

From this, we see that no GPIO pins are being actively controlled. Let's say we want to make pin 60 an output pin. I just have to send a command to _export_ to do this:

    root@beaglebone:~# echo 60 > $GPIO/export
    root@beaglebone:~# ls $GPIO -l
    total 0
    --w------- 1 root root 4096 Nov 20 11:42 export
    lrwxrwxrwx 1 root root    0 Nov 20 11:42 gpio60 -> ../../devices/virtual/gpio/gpio60
    lrwxrwxrwx 1 root root    0 Jan  1  2000 gpiochip0 -> ../../devices/virtual/gpio/gpiochip0
    lrwxrwxrwx 1 root root    0 Jan  1  2000 gpiochip32 -> ../../devices/virtual/gpio/gpiochip32
    lrwxrwxrwx 1 root root    0 Jan  1  2000 gpiochip64 -> ../../devices/virtual/gpio/gpiochip64
    lrwxrwxrwx 1 root root    0 Jan  1  2000 gpiochip96 -> ../../devices/virtual/gpio/gpiochip96
    --w------- 1 root root 4096 Jan  1  2000 unexport

Notice the addition of a file called **gpio60**. looking inside this file we'll see various control files:

    root@beaglebone:~# ls $GPIO/gpio60
    active_low  direction  edge  power  subsystem  uevent  value

we see by checking out the direction file that it's currently in the input state:

    root@beaglebone:~# cat $GPIO/gpio60/direction 
    in

Tm make this pin an output, we simply write "out" to this file:

   root@beaglebone:~# echo "out" > $GPIO/gpio60/direction 
   root@beaglebone:~# cat $GPIO/gpio60/direction 
   out

For the record, if you screw up the command, the BBB will let you know:

   root@beaglebone:~# echo "outt" > $GPIO/gpio60/direction 
   -bash: echo: write error: Invalid argument

Here's the process of setting pin 60 high, setting it low, and then disabling the pin:

    root@beaglebone:~# echo 1 > $GPIO/gpio60/value 
    root@beaglebone:~# echo 0 > $GPIO/gpio60/value 
    root@beaglebone:~# echo 60 > $GPIO/unexport
    root@beaglebone:~# ls $GPIO -l
    total 0
    --w------- 1 root root 4096 Nov 20 11:42 export
    lrwxrwxrwx 1 root root    0 Jan  1  2000 gpiochip0 -> ../../devices/virtual/gpio/gpiochip0
    lrwxrwxrwx 1 root root    0 Jan  1  2000 gpiochip32 -> ../../devices/virtual/gpio/gpiochip32
    lrwxrwxrwx 1 root root    0 Jan  1  2000 gpiochip64 -> ../../devices/virtual/gpio/gpiochip64
    lrwxrwxrwx 1 root root    0 Jan  1  2000 gpiochip96 -> ../../devices/virtual/gpio/gpiochip96
    --w------- 1 root root 4096 Nov 20 12:00 unexport

just keep in mind that pin 60 is still an output. we should go back in an reset it back to an input.

    root@beaglebone:~# echo 60 > $GPIO/export
    root@beaglebone:~# cat $GPIO/gpio60/direction 
    out
    root@beaglebone:~# echo "in" > $GPIO/gpio60/direction 
    root@beaglebone:~# cat $GPIO/gpio60/direction 
    in
    root@beaglebone:~# echo 60 > $GPIO/unexport

As an input, the controls for this pin are much the same. Simply apply the same concepts described above knowing that the pin is an input insted of an output, with  particular interest in the command `cat $GPIO/gpio60/value` to read the input.