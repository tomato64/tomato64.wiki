The BPI-R3 can run Tomato64 off an SD Card, or on the internal eMMC.  
Installation to SD Card is very simple while installation to eMMC is a little more involved.  
In my testing the read/write speeds is much faster on eMMC than on the SD Card, at least with the one I used, maybe others would be faster.  
If you do opt to run on SD card it is highly recommended to use a high quality SD Card.  
When using run-of-the-mill SD Cards I had laying around the house on occasion they would refuse to boot.  
[This](https://www.amazon.com/dp/B09X7DMBVF?ref=ppx_yo2ov_dt_b_fed_asin_title) is the one I ordered that seems to work well.  
The **A2** designation says the SD Card `meets the Application Performance Class 2 standard` and is well suited for running embedded device OS's.

# Installation
### Install to SD Card
* Grab the Tomato64 firmware images [here](https://tomato64.org/files/BPI-R3/)
* Download the SDCARD image and flash it to you SD Card
  * [balenaEtcher](https://etcher.balena.io/) is a good Open Source option
* Insert the SD Card in the BPI-R3 and set all dip switches to their high position (A=1 B=1 C=1 D=1)
* Plug in power  

If all goes well the router should boot into Tomato64.

### Install to eMMC
Installing to eMMC is a little more involved.  
It involves installing OpenWrt to the nand chip so we can install Tomato64 to eMMC from there.

* Download the OpenWrt BPI-R3 sdcard image from the [OpenWrt Firmware Selector](https://firmware-selector.openwrt.org/)
* Flash the image to an SD Card and boot with all dip switches in their high position (A=1 B=1 C=1 D=1)
  * [balenaEtcher](https://etcher.balena.io/) is a good Open Source option
*  Once you've booted into OpenWrt run the following to install OpenWrt to the nand chip
   * `fw_setenv bootcmd "env default bootcmd ; saveenv ; run ubi_init ; bootmenu 0"` and then **reboot**
     * On reboot OpenWrt will be installed to nand.
   * alternatively you can select the bootloader option to install to nand
* Now power off the device, set the dip switches to (A=1 B=0 C=1 D=0), and power back on
* Boot into OpenWrt and run the following
   * `fw_setenv bootcmd "env default bootcmd ; saveenv ; saveenv ; run emmc_init ; bootmenu 0"` and then **reboot**
     * On reboot OpenWrt will be installed to eMMC. 
   * alternatively you can select the bootloader option to install to eMMC
