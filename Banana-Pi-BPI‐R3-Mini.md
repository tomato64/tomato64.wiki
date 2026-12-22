The Banana Pi BPI-R3 Mini, when purchased new is usually dispatched unassembled, so you are aspected to put all the parts together. It's not difficult but requires time and some reading. Be mindful in case you are looking for a ready to go device this might not be the best option.

The BPI-R3 Mini comes with both 8GB eMMC flash and SPI-NAND (128 MiB).
The NAND particularly is the default booting partition and should come pre-installed with a vendor version of OpenWrt.
One potential option is to power the device via usb-c while using the leftmost port (LAN) to connect an Ethernet patch to your client device.

On the board there's really small "switch" which is difficult to spot unless you check the pictures or use a magnifier. This switch allows to set the booting partition between NAND, which should be the default and hopefully preinstalled with OpenWRT, or eMMC (were you'll need to install tomato64). If you boot immediately from eMMC the router will stay stuck with all the lights on and no progression. e.g. trying to boot from a partition where there's no OS available.

So the recommendation is to leave the installation on the NAND side untouched. This will give you a safe backup in case the installation fails and you won't be locked out. Consider the NAND similar to the CFE on Broadcom routers.
When doing the installation to eMMC set the hardware switch to boot from the NAND side to write the firmware.  
After installing switch back to eMMC to boot into the new installation.

OpenWRT will boot with IP 192.168.1.1 (SSH only no web interface), and since it has DHCP enabled by default no IP configuration is needed on the client NIC. The default credentials are root with no password.  **However**, since Tomato64 will not have DHCP enable by default to use a config that works throughout the installation you will probably want to set your IP statically to 192.168.1.2 or something.

The device I purchased came with the usb to serial cable which may come in handy for troubleshooting and flashing but it's not necessary for a basic installation.
The USB-C power port also has a built-in serial chip. If you computer has USB-C PD(Power Delivery) you can power the device and connect over the serial all in one cable. 
**However**, even on my relatively modern Dell PC with USB-C PD, it seems when the WiFi started it began to draw too much power would reboot spontaneously. So I always just use the included serial cable connected to the grid.  You may be able to boot, disable the wifi, and then try to run with USB-C PD.  I never tested that, but preventing WiFi from starting may help if the device draws more power than your USB-C port can provide.  
  
The uart serial pins aren't labeled, but [this](https://wiki.fw-web.de/doku.php?id=en:bpi-r3mini:start#debug-uart) explains their layout.  

## Installation
* For the initial installation grab the relevant files from [here.](https://tomato64.org/files/bananapi/bpi-r3-mini/). You'll specifically need these 4:
   * t**omato64-bpi-r3-mini-emmc-preloader.bin**
   * **tomato64-*-bpi-r3-mini.img.gz** --> the * identified the whatever release you are installing e.g. 2026.2
   * **EthMD32.DSP.bin**
   * E**thMD32.dm.bin**

* Make sure the the boot selector switch is set to boot from the NAND (this is usually the default position) and wait for OpenWrt to boot.  
* Copy (somehow) the files to /tmp on the device. Viable options are:
  * with `wget` from downloads links on the images page, e.g.
  * with scp `scp -O * root@192.168.1.1:/tmp`
  * or with winscp
  * via USB with `mount /dev/sda1 /mnt` + (assuming the files are in the USB root) `cp -rv /mnt/* /tmp/`
    * If USB mount fails you most likley need to install the appropriate filesystem support

Once you are connected (via serial/SSH or else) and the files are found under /tmp, run the following
```
cd /tmp

echo 0 > /sys/block/mmcblk0boot0/force_ro
dd if=tomato64-bpi-r3-mini-emmc-preloader.bin of=/dev/mmcblk0boot0

# Capture the exact filename into a variable
IMG_FILE=$(ls -1 tomato64-*-bpi-r3-mini.img.gz | head -n 1)
# This below is the actual firmware upload and can take 15-20 seconds
gunzip -c "$IMG_FILE" | dd of=/dev/mmcblk0 conv=fsync

echo 0 > /sys/block/mmcblk0boot1/force_ro
dd if=EthMD32.dm.bin of=/dev/mmcblk0boot1
dd if=EthMD32.DSP.bin bs=16384 seek=1 of=/dev/mmcblk0boot1

sync
```

* pay attention to the output of the above dd commands for errors
* If everything looks ok (e.g. no "0+0" size is reported back when writing) -> unplug the device
* Flip the switch on the board to now boot from eMMC
* Restore power to the device.

After doing those steps you should hopefully be up and running on Tomato64 responding at http://192.168.1.1 + root/admin

If the device is giving you issues booting from eMMC, run all the steps again.  

![F_cuBXKawAAYnSM](https://github.com/user-attachments/assets/f35be65f-8046-42cb-96fa-a66211d2484f)