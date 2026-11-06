Tomato64 for the Tenda BE12 Pro is installed in two steps, the same way OpenWrt is: first flash the OpenWrt **transition image** from the stock Tenda web interface, then flash Tomato64 from the transition image.  
Downloads for this device can be found at https://tomato64.org/  
**After downloading the zipped image, unzip the file to extract the .bin firmware file before proceeding with the installation.**

### Downloads

* **Transition image:** `be12 pro openWRT transfwr.bin`, from the Google Drive folder linked on the [OpenWrt BE12 Pro page](https://openwrt.org/toh/tenda/be12_pro#tab__option_a_-_using_transition_image): https://drive.google.com/drive/folders/1CAGYEBKFCbm5dd5A7TYB1Ez_YoLlf41D
* **Tomato64:** `tomato64-tenda-be12-pro-sysupgrade.bin` from https://tomato64.org/

### Installation Instructions

1. Connect an ethernet cable from LAN port **3**, **4** or **5** of the BE12 Pro to the ethernet port of your computer.
2. Log in to the stock Tenda web interface.
3. Go to **More > System Settings > Firmware Upgrade > Local Upgrade**, select `be12 pro openWRT transfwr.bin` and flash it.
4. The router will reboot into the transition image. This is a temporary OpenWrt install whose only purpose is to flash the real firmware.
5. Set your computer to get its IP address automatically (DHCP), or give it a static IP address of 192.168.1.2.
6. On your computer web browser, go to http://192.168.1.1 (https will not work) and log in to OpenWrt as `root` with no password.
7. Go to **System > Backup / Flash Firmware**, and under **Flash new firmware image** click **Flash image...**. Select `tomato64-tenda-be12-pro-sysupgrade.bin` and upload it.
8. **Uncheck the "Keep settings and retain the current configuration" box.** Tomato64 can't use OpenWrt's settings, and they must not be carried over.
9. Click **Continue** to start the flash. The router reboots into Tomato64 when it is done. Don't power it off during the flash.
10. Navigate to http://192.168.1.1 and you should be prompted for the Tomato64 username/password (root/admin)

#### Flashing from the command line instead (optional)

If you'd rather not use the OpenWrt web interface for steps 6-9, you can copy the image over and flash it from SSH. The `-n` option is what tells sysupgrade **not** to keep settings, so don't leave it out.
```sh
scp -O tomato64-tenda-be12-pro-sysupgrade.bin root@192.168.1.1:/tmp/
ssh root@192.168.1.1
sysupgrade -n /tmp/tomato64-tenda-be12-pro-sysupgrade.bin
```

### Notes

* If you are already running OpenWrt on the BE12 Pro, skip the transition image and flash the Tomato64 image directly from OpenWrt (steps 6-10). Again, make sure **Keep settings is unchecked**.
* Tomato64 uses the same flash layout as OpenWrt, so you can also go back to OpenWrt by flashing an OpenWrt sysupgrade image from the Tomato64 upgrade page.

### Recovery / Back to stock

These steps are from the OpenWrt wiki.

1. Hold the "Reset" button for 25 seconds.
2. Configure your computer ethernet interface with a static IP address of 192.168.1.2 (subnet mask 255.255.255.0).
3. On your computer web browser, go to http://192.168.1.1 to reach the web recovery, then upload and flash the stock Tenda firmware.
4. Set your computer back to getting its IP address automatically (DHCP).
<img width="800" height="800" alt="Tenda_BE12_Pro" src="https://github.com/user-attachments/assets/8b9a99cc-e48c-44fd-882c-f9f657935bc7" />

