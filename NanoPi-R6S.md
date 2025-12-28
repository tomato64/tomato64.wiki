# NanoPi R6S Installation Guide

## About SD Cards
* The NanoPi R6S can run Tomato64 off an SD Card, or on the internal eMMC.
* Installation to SD Card is very simple while installation to eMMC requires a few additional steps.
* In testing, read/write speeds are much faster on eMMC than on SD Card, at least with typical cards.
* If you do opt to run from SD card, it is highly recommended to use a high quality SD Card.
* Several generic cheap SD Cards may occasionally have read issues and refuse to boot.
* Look for SD Cards with an **A2** designation, which means the card `meets the Application Performance Class 2 standard` and is well suited for running embedded device operating systems.

# Installation

## Install to SD Card
* Grab the Tomato64 NanoPi R6S firmware image [here](https://tomato64.org/files/NANOPI-R6S/).
* Download the sysupgrade image and flash it to your SD Card.
  * [balenaEtcher](https://etcher.balena.io/) is a good open source option to image SD Cards.
* Insert the SD Card in the NanoPi R6S and plug in power.

If all went well, the router should boot into Tomato64.

## Install to eMMC
Installing to eMMC requires booting from SD Card first, then flashing the image to the internal storage.

### Steps
* Tomato64 NanoPi R6S firmware image is available [here](https://tomato64.org/files/NANOPI-R6S/).
* Download the sysupgrade image.
* Flash the sysupgrade image to an SD Card and boot the NanoPi R6S from it.
  * [balenaEtcher](https://etcher.balena.io/) is a good Open Source option to image SD Cards.
* Once you've booted into Tomato64 from the SD Card, transfer the sysupgrade image to the device.
  You can:
  * Use `wget` to download the firmware from the project web page [here](https://tomato64.org/files/R6S/).
  * Or use `scp` to transfer the firmware from another computer.
  * Or put the firmware onto a USB drive, plug it into the NanoPi R6S, and mount it.
* Once the sysupgrade image is on the device (e.g., in `/tmp`), run the following command:
  ```bash
  gunzip -c tomato64-r6s-sysupgrade.img.gz | dd of=/dev/mmcblk1 bs=1M conv=fsync
  ```
  * **Note:** On the NanoPi R6S, `/dev/mmcblk1` is the eMMC and `/dev/mmcblk0` is the SD Card.
* After the flash completes successfully, power off the device and remove the SD Card.
* Power on the device.

If all went well, the router should boot into Tomato64 from eMMC.