The Banana Pi BPI-R3 Mini comes with both 8G eMMC flash and SPI-NAND (128 MiB).  
It should come pre-installed with a vendor version of OpenWrt.  

The recommendation is to leave the installation on the NAND side untouched.  
When doing the installation to eMMC set the hardware switch to boot from the NAND side to write the firmware.  
After installing switch back to eMMC to boot into the new installation.  

The device I purchased came with the usb to serial cable which may come in handy for troubleshooting.  
The USB-C power port also has a built-in serial chip.
If you computer has USB-C PD(Power Delivery) you can power the device and connect over the serial all in one cable.  
**However**, even on my relatively modern Dell PC with USB-C PD, it seems when the Wifi started it began to draw too much power would reboot spontaneously. So I always just use the included serial cable.  You may be able to boot, disable the wifi, and then try to run with USB-C PD.  I never tested that, but preventing wifi from starting may help if the device draws more power than your USB-C port can provide.  
  
The uart serial pins aren't labeled, but [this](https://wiki.fw-web.de/doku.php?id=en:bpi-r3mini:start#debug-uart) explains their layout.  

## Installation
* Gather all the files you'll need. u-boot files can be found on my website [here.](https://tomato64.org/files/BPI-R3-MINI/U-Boot/)
  * My `*-emmc-gpt.bin` file is modified to allow you to use all of the 8Gb Emmc.
* Grab a Tomato64 firmware image [here.](https://tomato64.org/files/BPI-R3-MINI/)
* First switch the boot selector to boot from the NAND and wait for OpenWrt to boot.  
* Copy the files to /tmp on the device.
  * with scp on the command line
  * or with winscp
  * or load files to usb and mount with `mount /dev/sda1 /mnt`  
  
* Over the serial connection (I used putty) or over SSH run the following
```
wipefs -a /dev/mmcblk0  (opkg update && opkg install wipefs)
dd if=/dev/zero of=/dev/mmcblk0 bs=1M count=250
cd /tmp
dd if=openwrt-mediatek-filogic-bananapi_bpi-r3-mini-emmc-gpt.bin of=/dev/mmcblk0
reboot

(Reload files again as /tmp will be wiped after reboot)

cd /tmp
echo 0 > /sys/block/mmcblk0boot0/force_ro
dd if=openwrt-mediatek-filogic-bananapi_bpi-r3-mini-emmc-preloader.bin of=/dev/mmcblk0boot0
dd if=openwrt-mediatek-filogic-bananapi_bpi-r3-mini-emmc-bl31-uboot.fip of=/dev/mmcblk0p3
dd if=openwrt-mediatek-filogic-bananapi_bpi-r3-mini-initramfs-recovery.itb of=/dev/mmcblk0p4
dd if=tomato64-bpi-r3-mini-sysupgrade.itb of=/dev/mmcblk0p5  (adjust image name if needed)

echo 0 > /sys/block/mmcblk0boot1/force_ro
dd if=EthMD32.dm.bin of=/dev/mmcblk0boot1
dd if=EthMD32.DSP.bin bs=16384 seek=1 of=/dev/mmcblk0boot1

sync
```

* Unplug the device
* Flip the switch to boot from eMMC
* Restore power to the device.

If the device is giving you issues booting from eMMC, run all the steps again.  
You could also try wiping the entire eMMC drive with `dd if=/dev/zero of=/dev/mmcblk0 bs=1M` if its being difficult.