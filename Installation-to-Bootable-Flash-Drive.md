Perhaps the easiest way to try out Tomato64 is to put it on a bootable flash drive.  

1. Download and extract the **.img** file to your machine
2. Windows users can use the free [Rufus](https://rufus.ie/en/) utility to create a bootable USB using the image file.
    * Linux users can use the **dd** commaned
3. Plug it in your computer and boot from the bootable USB you just created.
    * Use the **uefi** image for machines that boot with UEFI (you will probably need to disable Secure Boot if it's enabled), or the **bios** image for machines that only support legacy BIOS boot.  

Running from the flash drive is persistent, meaning that your configuration will be saved between reboots.  

![rufus](https://github.com/tomato64/tomato64/assets/2523667/cd71c8d8-8800-413b-a2f3-87b1099491c2)
