The Banana Pi BPI-R3 Mini comes with both 8G eMMC flash and SPI-NAND (128 MiB).  
It should come pre-installed with a vendor version of OpenWrt.  

The recommendation is to leave the installation on the NAND side untouched.  
When doing the installation to eMMC set the hardware switch to boot from the NAND side to write the firmware.  
After installing switch back to eMMC to boot into the new installation.  

The device I purchased came with the usb to serial cable which may come in handy for troubleshooting and flashing.  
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

After doing those steps you should hopefully be up and running on Tomato64!  

If the device is giving you issues booting from eMMC, run all the steps again.  
You could also try wiping the entire eMMC drive with `dd if=/dev/zero of=/dev/mmcblk0 bs=1M` if its being difficult.  
  
  
## Caveats
On the BPI-R3 Mini instead of an ext4 partition for the root filesystem (like the GL-MT6000), it has a squashfs filesystem with an f2fs overlay. This is how OpenWrt is setup for this device, but you do still get a writable filesystem.  The partition layout may or may not change in the future, but as it currently there are a couple caveats.

* Upgrades with the .tzst file cannot update the kernel.
  * If there is not a kernel change between your current version of Tomato64 and the new version of Tomato64 then this shouldn't be an issue.  If there is a new kernel in the latest version of Tomato64 that you are flashing, you'll be stuck on the old kernel, but I believe the system should still function (untested so far).
  * If you want to upgrade to the latest kernel you will have to flash the new `tomato64-bpi-r3-mini-sysupgrade.itb` file laid out in the installation above.  You don't need to do the whole process, just that single file. **Make sure** you do a backup of your nvram settings and anything else you may have placed on the eMMC, because it **may** not be preserved through this process.
* Docker may have issues as is uses an overlayfs, and when you stack multiple overlayfs filesystems it doesn't seem to like it. There may be some ways to workaround it, or you may need to use an nvme drive for docker to utilize.