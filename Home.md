The following assume basic familiarity with the BBB file structure. If you have trouble keeping up with which folders to navigate to, and/or write data to, refer to $THIS_PAGE.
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