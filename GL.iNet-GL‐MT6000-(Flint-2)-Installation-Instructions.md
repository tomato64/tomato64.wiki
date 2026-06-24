Tomato64 for the GL.iNet GL-MT6000 can be installed from the OEM Recovery Web Interface.  
Downloads for this device can be found at [https://tomato64.org/](https://tomato64.org/)  
**After downloading the zipped image, unzip the file to extract the .bin firmware file before proceeding with the installation.**

### Installation Instructions

Follow these instruction taken from the OpenWrt wiki page with some modifications.

1. Configure your computer ethernet interface with a static IP address of 192.168.1.2.
2. Connect an ethernet cable from a LAN port (lan2-5) of the MT6000 to the ethernet port of your computer.
3. Unplug the power cord from the MT6000.
4. Press and hold the “Reset” button on the MT6000, then plug in the power lead while still holding the button.
5. Keep holding the button. The LED will flash blue 6 times and then turn white and stay solid. Then release the button.
6. On your computer web browser, go to http://192.168.1.1, you will see the u-boot web interface.
7. Select the Tomato64 sysupgrade image then click upload, then continue to flash the MT6000.
8. When you see "UPDATE IN PROGRESS" wait about 2.5 minutes, then unplug and plug in the router again.
9. Navigate to 192.168.1.1 and you should be prompted for the Tomato64 username/password (root/admin)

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