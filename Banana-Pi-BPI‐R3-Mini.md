


```
wipefs -a /dev/mmcblk0  (opkg update && opkg install wipefs)
dd if=/dev/zero of=/dev/mmcblk0 bs=1M count=250

dd if=openwrt-mediatek-filogic-bananapi_bpi-r3-mini-emmc-gpt.bin of=/dev/mmcblk0
reboot

echo 0 > /sys/block/mmcblk0boot0/force_ro
dd if=openwrt-mediatek-filogic-bananapi_bpi-r3-mini-emmc-preloader.bin of=/dev/mmcblk0boot0
dd if=openwrt-mediatek-filogic-bananapi_bpi-r3-mini-emmc-bl31-uboot.fip of=/dev/mmcblk0p3
dd if=openwrt-mediatek-filogic-bananapi_bpi-r3-mini-initramfs-recovery.itb of=/dev/mmcblk0p4
dd if=tomato64-bpi-r3-mini-sysupgrade.itb of=/dev/mmcblk0p5

echo 0 > /sys/block/mmcblk0boot1/force_ro
dd if=EthMD32.dm.bin of=/dev/mmcblk0boot1
dd if=EthMD32.DSP.bin bs=16384 seek=1 of=/dev/mmcblk0boot1

sync
```
