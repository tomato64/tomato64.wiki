### Running:
Tomato64 can be run directly from .iso without installation media needed. This is usually the preferred option for low spec devices and/or where availability is key (e.g. without a disk there's a component less that can fail). To run from livecd you just need a booting media like a USB stick, a PXE network setup or similar.

### Installing:
You now can install Tomato64 using the live cd image. 

If you are installing from USB (bare metal), use a utility like Rufus to flash the ISO image to you flash drive.  
If you are installing to a virtual machine, use the ISO directly in your VM of choice.

Once you've booted into the live environment, simply run `setup-tomato64`.  
It will ask what disk you would like to use, and whether you would like to create a separate partition for /opt.

![setup-tomato64](https://github.com/tomato64/tomato64/assets/2523667/6249fb10-da7d-4b38-aacf-81717cd0c574)
