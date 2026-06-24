Tomato64 for the GL.iNet GL-MT6000 can be installed from the OEM Recovery Web Interface.  
Downloads for this device can be found at [https://tomato64.org/](https://tomato64.org/)  
**After downloading the zipped image, unzip the file to extract the .bin firmware file before proceeding with the installation.**

### Installation Instructions

Follow these instruction taken from the OpenWrt wiki page with some modifications.

0. Download the **sysupgrade** Tomato64 image from tomato.org and extract the .bin form the .zip archive.
1. Connect an ethernet cable from a LAN port (lan2-5) of the MT6000 to the ethernet port of your computer.
2. Configure your computer ethernet interface with a static IP address like 192.168.1.2.
3. Unplug the power cord from the MT6000.
4. Press and hold the “Reset” button on the MT6000, then plug in the power lead while still holding the button.
5. Keep holding the button while the LED flashes blue 6 times and then turn white and stay solid. At this point only release the button.
6. On your computer web browser, go to http://192.168.1.1 (https will not work), you will see the u-boot web interface. 
7. Select the whatever **sysupgrade** filename.bin on the GUI, then press "upload" and wait. If everything goes well it will enventually display "The firmware has been uploaded, please click **Update**". 
8. So click Update and wait. The process is split into two: **Upload** first and only then **update** (a.k.a. upgrade in this context)
9. When you eventually see the "UPDATE IN PROGRESS" message this **will not** display any further message, not even when it completes. You must instead wait a minimum of 2min and 30 seconds before manually power cycling the router.
10. Once it boots, navigate again to 192.168.1.1, this time you should be prompted for the Tomato64 username/password (root/admin)

For some reason my images don't always confirm the flash is complete and automatically reboot. Either because they are so large or there's something else I need to do when creating the images. You can see what's going on with the serial console, but that requires soldering on headers to gain access.  
On my device I timed that it took almost 2 minutes for the flash to complete, so 2.5 minutes should be time enough, but you could wait a little longer just to be sure.  You shouldn't be too worried if you stop the flash before it's completed or lose power, you can boot again into the OEM recovery web interface and begin again.

### Images
<img src="https://github.com/user-attachments/assets/cdee58f0-eab3-43b9-9e4f-e3e06907c621" width="700">

<img src="https://github.com/user-attachments/assets/87ed17d5-df0c-4292-b065-af3d5cc834b9" width="700">

**Make sure to plug into the 1G lan ports when performing the installation**

<img src="https://github.com/user-attachments/assets/399238d5-bf8f-4627-8822-fc929e39c679" width="700">

**Wait 2.5 minutes from seeing this screen before you unplug and re-plug the router.**

<img src="https://github.com/user-attachments/assets/a52920f2-2583-4680-8c87-c6eefab369cb">

**This is what the serial console looks like.**