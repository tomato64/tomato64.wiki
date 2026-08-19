## Preconditions

you are dealing with a baremetal device (no OpenWRT installed on the NAND partition, or (like I did) you messed up badly the configuration and you are unable to boot from either NAND or eMMC. So the device is bricked and has no working bootable code. Your client device is Windows. 

Contrary to other routers this device doesn't support TFTP from HW, nor is able to boot from any other local storage other than NAND/eMMC (not even NVME). Also there's no HW reset pin/switch. NOTE: In truth you could boot from other media (SD/NVME/TFTP,etc), but U-BOOT needs to loaded and run from NAND first, so it's a catch 22 situation. You must have a working bootable partition to be able to do anything with this device.


The pproach taken here is to run a compatible Linux in RAM on the device itself and perform whatever flashing/repairing operation needed from this environment. This includes uploading the u-boot, and flash it so that it can boot the recovery environment from NAND including a basic version of OpenWRT. Once this is achieved the standard eMMC installation procedure can be followed. To feed Linux we need to relay on the USB-UART adaptor and a utility called **mtk_uartboot** running on your client.

There are a number of way to recover this but it was desided to go for USB storage, as this is the simplet and fastest method.


## Preparation

- Place the booting switch on the Banana to eMMC
- Prepare a USB drive formatted in FAT32
- Download this file into the USB:
```
https://drive.google.com/file/d/1MFVF2ir4Vwm8cLI06j5WFdDSx8QFrykC/view?usp=drive_link
```

- Download the [mtk_uartboot](https://github.com/981213/mtk_uartboot/releases) relevant to your system, place it locally on your disk e.g. C:\recovery
- plug the USB-UART in your device. THe USB-UART will have the pins labelled, on the banana side connections from the edge of board: GND,RX,TX (remember RX/TX swap on your adaptor). Once plugged, open your device manager and note down the COM reference e.g. COM8
- Download the files needed to run Linux in RAM under the same recovery folder:
[bpi-r3mini_ram_bl2.bin](https://drive.google.com/file/d/1nLJym1CVdXpXFwn3ZS-izop_TSz4zF3b/view?usp=drive_link)
[bpi-r3mini_ram_fip.bin](https://drive.google.com/file/d/1mAB8fFNAHp1Q5rClDQiM1hhaDys68bE5/view?usp=drive_link)


- So to recap:
```
C:\> dir c:\recovery
bpi-r3mini_ram_bl2.bin
bpi-r3mini_ram_fip.bin
mtk_uartboot.exe
```

Assuming E: is the USB drive
```
C:> dir E:\
mtk-bpi-r3mini-NAND-20231115-single-image.bin
```


## Setting up the RAM environment

- assuming you are in the correct folder (C:\recovery in my example) and the Banana usb-c is unplugged, run this command:
```
././mtk_uartboot.exe -s COM8 --aarch64 --payload bpi-r3mini_ram_bl2.bin --fip bpi-r3mini_ram_fip.bin
```
the command will hang on a sort of handshake phase waiting for somethign to happen. Good.
- plug in the usb-c to power on the Banana. NOTE: Assuming your device has both NAND and eMMC unusable, the device will NOT power up (leave alone boot up) at this stage. You should instead see some leds (if any) on the USB-UART. This is normal.
- Look at the USB-UART, identify and unplug briefly the TX pin on the UART side and plug it back immediately, you're expected to perform this within 100-200ms. You can't unplug the USB-UART! You must act on the pins. There's no need to fully detach, just slide the TX out until it looses contact and push it back immediately. Essentially, the very moment the TX loses contact, the 3.3V are not sent any longer and the board powers up, so plug the TX back as soon as you can for the uartboot to complete the handshake and send Linux to the device.
- if you did everything right it should show you an output similar to this
```
mtk_uartboot - 0.1.1
Using serial port: COM8
Handshake...
hw code: 0x7986
hw sub code: 0x8a00
hw ver: 0xca01
sw ver: 0x1
Baud rate set to 460800
sending payload to 0x201000...
Checksum: 0xdb77
Setting baudrate back to 115200
Jumping to 0x201000 in aarch64...
Waiting for BL2. Message below:
==================================
NOTICE:  BL2: v2.13.0(release):Alarm ATF BPIR3M RAM 2.13r46.17174.3c1f864e2
NOTICE:  BL2: Built : 16:39:54, Mar  3 2026
NOTICE:  WDT: Cold boot
NOTICE:  WDT: disabled
NOTICE:  CPU: MT7986 (2000MHz)
NOTICE:  EMI: Using DDR4 settings
NOTICE:  EMI: Detected DRAM size: 2048MB
NOTICE:  EMI: complex R/W mem test passed
NOTICE:  Starting UART download handshake ...
==================================
BL2 UART DL version: 0x10
Baudrate set to: 921600

```

When completed you should notice the TX led (assuming you have leds on your USB-UART at all) "fully on" or flickering very fast with occasional blinking of the RX led. This means you are sending data to the device RAM and a basic Linux will run from there once done. The upload process is expected to complete within 10-15 seconds.

- Once the process completes it should return to the prompt e.g.
```
FIP sent.
==================================
NOTICE:  Received FIP 0x24dd1e8 @ 0x4a000000 ...
==================================
```

- At this point your COMx is released and you can connect via a whatever serial terminal (TeraTerm, Putty, etc) at "COMx 115200 8N1 no-flow-control".
Type enter and you should see:
```
BPI-R3M>
```

At this point the leftmost 4 lights on the board (red, green and 2x blue) are all lit. On the USB-UART (if you have leds at all) you should see only the power led lit. Now you are 1/2 way, your banana R3 mini runs Linux from RAM but it still doesn't have an bootable/unusable filesystem.


## Installation on NAND
Your boot switch is hopefully still set on eMMC.
You have the only file needed on the root of the FAT32 formatted USB pendrive which you should plug in now.

```
BPI-R3M> usb start
BPI-R3M> fatls usb 0:1
BPI-R3M> setenv loadaddr 0x46000000
BPI-R3M> fatload usb 0:1 ${loadaddr} mtk-bpi-r3mini-NAND-20231115-single-image.bin
BPI-R3M> mtd erase spi-nand0
BPI-R3M> mtd write spi-nand0 ${loadaddr} 0 ${filesize}
```

### Verification
```
BPI-R3M> mtd read spi-nand0 ${loadaddr} 0 0x10000
BPI-R3M> md ${loadaddr} 0x40
46000000: 4e495053 21444e41 00000001 00000010  SPINAND!........
```
The last command will print out many lines but on the very first you should see a valid header (e.g. **SPINAND!**)


## Finalisation
```
reset
```
- then unplug
- move the boot switch to NAND
- power on and let it boot
- You might want to unplug and plug back the USB-UART to allow the booting, on the very same COMx a menu will appear, this means you have fully restore the NAND booting functionality of your device.
- if you now need to install Tomato64 follow the [eMMC installation guide](Banana-Pi-BPI%E2%80%90R3-Mini).