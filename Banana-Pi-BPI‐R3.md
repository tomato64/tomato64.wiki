* The BPI-R3 can run Tomato64 off an SD Card, or on the internal eMMC.  
* Installation to SD Card is very simple while installation to eMMC is a little more involved.  
* In my testing the read/write speeds is much faster on eMMC than on the SD Card, at least with the one I used, maybe others would be faster.  
* If you do opt to run from SD card it is highly recommended to use a high quality SD Card.  
* Several generic cheap SD Cards I tried on occasion would have read issues and refuse to boot.
* [This](https://www.amazon.com/dp/B09X7DMBVF?ref=ppx_yo2ov_dt_b_fed_asin_title) is the one I ordered that seems to work well. You can get a lower capacity one if you want though.
* The **A2** designation says the SD Card `meets the Application Performance Class 2 standard` and is well suited for running embedded device OS's.

# Installation
## Install to SD Card
* Grab the Tomato64 BPI-R3 sdcard firmware image [here](https://tomato64.org/files/bananapi/bpi-r3/).
* Download the SDCARD image and flash it to you SD Card.
  * [balenaEtcher](https://etcher.balena.io/) is a good open source option to image SD Cards.
* Insert the SD Card in the BPI-R3, set all dip switches to their high position (A=1 B=1 C=1 D=1), and plug in power.

If all went well the router should boot into Tomato64

## Install to eMMC
Installing to eMMC is a little more involved.  
The installation steps below will perform the following
1. Install OpenWrt to SD Card
2. Install OpenWrt to nand
3. Install OpenWrt to eMMC (we just to get some needed boot files installed)
4. Install Tomato64 to eMMC

*  For some of the steps you can choose to run a command from within the OpenWrt environment,  
or if you have serial console connected you can select install options from the bootloader menu.  

*  Some of the steps will require you to adjust the dip switches on the side of the device.  
(A=1) for example means to set dip switch A to its 'high' position.  
(B=0) means to set the dip switch or its 'down position, angled toward the board.

### Steps
* Tomato64 BPI-R3 eMMC firmware images are available [here](https://tomato64.org/files/bananapi/bpi-r3/)
* Download the OpenWrt BPI-R3 sdcard image from the [OpenWrt Firmware Selector](https://firmware-selector.openwrt.org/)
* Flash the image to an SD Card and boot with all dip switches in their high position (A=1 B=1 C=1 D=1).
  * [balenaEtcher](https://etcher.balena.io/) is a good Open Source option to image SD Cards.
*  Once you've booted into OpenWrt run the following to install OpenWrt to the Nand chip.
   * `fw_setenv bootcmd "env default bootcmd ; saveenv ; run ubi_init ; bootmenu 0"` and then **reboot**.
     * On reboot OpenWrt will be installed to Nand.
   * alternatively you can select the bootloader option to install to Nand.
* Now power off the device, set the dip switches to (A=1 B=0 C=1 D=0), and power back on.
* Boot into OpenWrt on Nand and run the following.
   * `fw_setenv bootcmd "env default bootcmd ; saveenv ; saveenv ; run emmc_init ; bootmenu 0"` and then **reboot**.
     * On reboot OpenWrt will be installed to eMMC (to install needed boot file) .
   * alternatively you can select the bootloader option to install to eMMC.
* After installing OpenWrt to eMMC boot again into OpenWrt on Nand (leave the dip switches where they are).
* Transfer the BPI-R3 eMMC to /tmp.  You can...
   * wget the firmware from the project web page [here](https://tomato64.org/files/bananapi/bpi-r3/).
   * or scp the firmware from another computer.
   * or put firmware onto a USB drive and plug into the BPI-R3 and mount (requires installing USB packages and the correct filesystem).
*  Run the following command.
   * `gunzip -c tomato64-bpi-r3-emmc.img.gz  | dd of=/dev/mmcblk0 conv=fsync`
*  Power off the device, set dip switches to (A=0 B=1 C=1 D=0), and power back on.

If all went well the router should boot into Tomato64