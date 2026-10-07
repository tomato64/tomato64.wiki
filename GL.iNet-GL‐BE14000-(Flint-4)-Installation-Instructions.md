Tomato64 for the GL.iNet Flint 4 can be installed from the OEM Recovery Web Interface.  
Downloads for this device can be found at https://tomato64.org/  
**After downloading the zipped image, unzip the file to extract the .bin firmware file before proceeding with the installation.**

### Installation Instructions

1. Configure your computer ethernet interface with a static IP address of 192.168.1.2.
2. Connect an ethernet cable from one of the 2.5G LAN ports of the Flint 4 to the ethernet port of your computer.
3. Press and hold the “Reset” button on the Flint 4, then power on the router while still holding the button.
4. Keep holding the button. The screen will show a countdown. Keep holding until the countdown completes, then release the button.
5. On your computer web browser, go to 192.168.1.1, you will see the u-boot web interface.
6. Select the Tomato64 sysupgrade image then click upload, then continue to flash the Flint 4.
7. Once the update has started, wait 3 minutes, then power the router off and back on.
8. Navigate to 192.168.1.1 and you should be prompted for the Tomato64 username/password (root/admin)

You can also flash directly from the OpenWrt upgrade page.

<img width="768" height="768" alt="be14000_1" src="https://github.com/user-attachments/assets/4342e6f9-79cc-48f6-a95c-9eef5f629690" />
<img width="768" height="768" alt="be14000_5" src="https://github.com/user-attachments/assets/e2780c0b-df9a-45da-9b6e-e15de0af0f4d" />


