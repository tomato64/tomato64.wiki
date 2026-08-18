*Work in Progress...*


***


## Preconditions

you are dealing with a baremetal device (no OpenWRT installed on the NAND partition, or (like I did) you messed up badly the configuration and you are unable to boot from either NAND or eMMC.
So the device is bricked and has no working bootable code.

Contrary to other routers this device doesn't support TFTP from HW, nor is able to boot from any other local storage other than NAND/eMMC (not even NVME). Also there's no HW reset pin/switch. There's instead a need to load and run in RAM a compatible Linux on the device itself and perform whatever operation from this environment only. This includes uploading the Open-WRT and flash it so that it can boot the recovery environment from NAND. Once this is achieved the standard eMMC installation procedure can be followed.

## Preparation

- Place the booting switch to eMMC for this "NAND recovery procedure". It doesn't boot any ways, but there's a reason for this action. 
- Download these two files:
```
https://ftp.woudstra.mywire.org/uartboot/uart-bpir3m-atf.bin
https://ftp.woudstra.mywire.org/uartboot/uart-bpir3m-fip.bin
```

- Download the [mtk_uartboot](https://github.com/981213/mtk_uartboot/releases) relevant to your system, place it in the very same folder where the .bin referenced above live.
- plug the USB-UART in your device. THe USB-UART will have the pins labeled, on the banana side connections from the edge of board: GND,RX,TX (remember RX/TX swap on your adaptor). Once installed open your device manager and note down the COM reference e.g. COM8

## Setting up the RAM environment

- assuming you are in the correct folder run this command:
```
./mtk_uartboot.exe -p uart-bpir3m-atf.bin -f uart-bpir3m-fip.bin --aarch64 -s COM8
```
the command will hang on a sort of handshake phase.
- plug the usb-c. NOTE: Assuming your device has both NAND and eMMC unusable, the device will NOT power up (leave alone boot up) at this stage but you should see some leds on the USB-UART. This is normal.
- unplug briefly the TX pin on the UART side and plug it back immediately (there's no need to fully detach, just slide it out until it looses contact and push it back).
Essentially, the very moment the TX loses contact, the 3.3V are not sent any longer and the board powers up, so plug the TX back as soon as you can for normal serial operations to happen.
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

Now you should notice the TX led (assuming you have leds on your USB-UART) "fully on" or flickering very fast with occasional blinking of the RX led. This means you are sending data to the device RAM and a basic Linux will run from there once done. The upload process can take up to 8-12 min.

- Once the process completes it should return to the prompt e.g.
```
FIP sent.
==================================
NOTICE:  Received FIP 0x24dd1e8 @ 0x4a000000 ...
==================================
```

- At this point your COMx is released and you can connect via a whatever serial terminal at "COMx 115200 8N1 no-flow-control".
Type enter and you should see:

```
bash-5.3#
```

The leftmost 4 lights on the board (red, green and 2x blue) are all on at this stage and only the power led (if any) is powered on the USB-UART. Now you are 1/2 way, your banana R3 mini runs Linux from RAM but it still doesn't have an bootable/unusable filesystem.

***

## Uploading Open-WRT for intallation on NAND

The best way to upload the files on the device is via USB. Make sure you have a USB stick formatted FAt32.


- Change the boot switch to eMMC

- copy file to USB formatted FAT32
https://drive.google.com/file/d/1MFVF2ir4Vwm8cLI06j5WFdDSx8QFrykC/view?usp=drive_link

- Once the UB with the correct files is plugges into the Banana:
```
usb start
ls usb 0:1
```

- Set load address
```
setenv loadaddr 0x46000000
```

- Load the single-image into RAM
```
fatload usb 0:1 $loadaddr mtk-bpi-r3mini-NAND-20231115-single-image.bin
```

- Completely erase the NAND
```
mtd erase spi-nand0
```

- Write the entire stock image
```
mtd write spi-nand0 $loadaddr 0x0 $filesize
```

- Reboot
```
reset
```

- Change the boot switch to NAND

***

## Installing Open-WRT on NAND


***

To be continued...