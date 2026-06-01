Tomato64 for the GL.iNet GL-MT3600BE can be installed from the OEM Recovery Web Interface.
Downloads for this device can be found at https://tomato64.org/
**After downloading the zipped image, unzip the file to extract the .bin firmware file before proceeding with the installation.**

Installation Instructions

1. Configure your computer ethernet interface with a static IP address of 192.168.1.2.
2. Connect an ethernet cable from the LAN port of the MT3600BE to the ethernet port of your computer. Make sure nothing is plugged into the WAN port.
3. Press and hold the “Reset” button on the MT3600BE, then plug in the power while still holding the button.
4. Keep holding the button. The LED will flash several times until it goes solid.
5. On your computer web browser, go to 192.168.1.1, you will see the u-boot web interface.
6. Select the Tomato64 sysupgrade image then click upload, then continue to flash the MT3600BE.
7. Navigate to 192.168.1.1 and you should be prompted for the Tomato64 username/password (root/admin)

You can also flash directly from the OpenWrt upgrade page.