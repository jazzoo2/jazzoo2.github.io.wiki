I've been poking at a set "Wireless" cameras on and off for several months now.

What I found out.
* These are WiFi 2.4GHz **only** cameras using RTL8188eu USB module soldered directly to the USB port of the processor.   
* There is an unpopulated (3.3V) serial interface (TX, RX, GND) that works BOTH for u-boot and the kernel.
* The software is the usual consumer hybrid of U-Boot + Linux + Busybox + Binary-blobs.
* The storage device is an SPI-Flash chip
* The kernel has _some_ of the drivers compiled in
* There is **alot** of bloat through-out
* The quality of the software IMHO is very near a college freshman year project with hints of both "cut-n-paste" and "script-kiddy" thrown-in to enhance the over-all flavor.  Basically your "normal", commercial, nearly unmaintainable, security _mostly_ through obscurity, it "works" pile of code.
* Two of the MTD partitions are mounted to provide the ROOT_FS. The "primary" partition is a squashfs AND the developers were kind enough to mess with the squash_fs header encoding(s) to make it incompatable with squash_v_4 tools.  The other partition is a JFFS2 image mounted at /etc/jffs2 containing "some" of the configuration files.

Overall, this is a mixed bag.  
