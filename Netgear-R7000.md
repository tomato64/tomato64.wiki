# Netgear R7000: Installing Tomato64

This page explains how to move a Netgear R7000 from FreshTomato to Tomato64, how to go back, and how to recover if something goes wrong.

> [!IMPORTANT]
> Read the whole page before you start. Do every step with a **wired** connection to one of the router's LAN ports. Do not use WiFi.

## Why the R7000 needs a special procedure

The R7000's flash chip is 128 MB. Netgear's bootloader (CFE) only gives the firmware 32 MB. Directly after that space sits a small, unit-specific block called **board_data**. It holds:

- your router's MAC addresses
- the WiFi radio calibration values
- the board ID and serial number

The bootloader reads board_data on every boot. **There is no other copy of it, and it cannot be re-created**.

Tomato64 is about 78 MB, so it does not fit in the 32 MB space. It has to be written right over the board_data location. To do that safely, you first install a **bridge build** of FreshTomato. It:

- makes a copy of board_data at the end of the flash, where Tomato64 will never write
- lets the web upgrade page write an image as large as Tomato64
- refuses to erase NVRAM when that would lose your MAC addresses or calibration
- sets a bootloader option (`bypass_board_id`) so that Netgear's recovery tool keeps working
- puts board_data back in its original place when you return from Tomato64

You can go back to FreshTomato at any time. The rest of this page covers the details.

## What you need

| Item | Notes |
|---|---|
| A Netgear R7000 running **FreshTomato** | If it still runs Netgear's own firmware, install FreshTomato first (see the FreshTomato documentation). Let it boot once, then continue here. |
| **Bridge build, `.trx`**: the file with `T64bridge` in its name | Used to install the bridge from FreshTomato, and to come back from Tomato64. |
| **Bridge build, recovery `.chk`**: the file with `T64recovery` in its name | Only needed for emergency recovery with nmrpflash. Keep it anyway. |
| **Tomato64 image**: `netgear-r7000.trx` | |
| A **stock FreshTomato** R7000 `.trx` | Only needed to return fully to FreshTomato. |
| A PC with an Ethernet port | Windows, Linux or macOS |
| An SSH/SCP client | Built into Windows 10/11, Linux and macOS. WinSCP also works if you set it to the **SCP** protocol. |
| [nmrpflash](https://github.com/jclehner/nmrpflash) (optional) | Only for emergency recovery |
| About 30 minutes | Most of it is waiting |

## Before you start: give your PC a static IP address

During this procedure the router reboots several times, and its DHCP server isn't always ready when your PC asks for an address. Windows in particular then gives up for about 5 minutes. A fixed address on your PC avoids that wait.

Set your PC's **wired** network adapter to:

| Setting | Value |
|---|---|
| IP address | `192.168.1.200` |
| Subnet mask | `255.255.255.0` (prefix length `24`) |
| Gateway | `192.168.1.1` |
| DNS server | `192.168.1.1` |

`192.168.1.200` is outside the router's default DHCP range (`192.168.1.2`–`192.168.1.50`), so it won't clash with other devices.

<details>
<summary>Windows</summary>

**Settings → Network & internet → Ethernet → IP assignment → Edit → Manual**. Switch on **IPv4** and enter the values above.

Or, in a command prompt run as administrator (replace `Ethernet` with your adapter's name from `ipconfig`):

```bat
netsh interface ipv4 set address name="Ethernet" static 192.168.1.200 255.255.255.0 192.168.1.1
```

To go back to automatic (DHCP) afterwards:

```bat
netsh interface ipv4 set address name="Ethernet" dhcp
```

</details>

<details>
<summary>Linux</summary>

Add the address next to whatever the interface already has. It goes away at the next reboot. Replace `eth0` with your interface name from `ip link`:

```sh
sudo ip addr add 192.168.1.200/24 dev eth0
```

To remove it afterwards:

```sh
sudo ip addr del 192.168.1.200/24 dev eth0
```

</details>

<details>
<summary>macOS</summary>

**System Settings → Network → Ethernet → Details → TCP/IP**. Set **Configure IPv4** to **Manually** and enter the values above.

</details>

> [!NOTE]
> If your FreshTomato uses a different LAN address than `192.168.1.1`, use an address in *its* subnet for Steps 1 and 2. Switch to `192.168.1.200` before Step 3, because Tomato64 always starts at `192.168.1.1`.

## Step 1: Back up the factory data (FreshTomato)

Do this first, and keep the files somewhere safe, off the router. If the board_data block is ever lost, this backup is the **only** way to restore your MAC addresses and WiFi calibration.

> [!CAUTION]
> `board_data.bin` contains your router's serial number and its factory WiFi passwords. Do not post it publicly.

1. In FreshTomato, go to **Administration → Admin Access** and enable **SSH**. Then connect to the router:

   ```sh
   ssh root@192.168.1.1
   ```

   Use your router's address if it isn't `192.168.1.1`.

2. On the router, copy the three important flash partitions to `/tmp`:

   ```sh
   for p in boot nvram board_data; do
     n=$(grep "\"$p\"" /proc/mtd | cut -d: -f1)
     dd if=/dev/${n}ro of=/tmp/$p.bin bs=128k
   done
   md5sum /tmp/boot.bin /tmp/nvram.bin /tmp/board_data.bin
   ```

   Write down the three checksums.

3. On your PC, copy the files off the router:

   ```sh
   scp -O 'root@192.168.1.1:/tmp/*.bin' .
   ```

   The `-O` is required, because the router's SSH server does not support SFTP. Check that the checksums on your PC match the ones from the router.

4. *(Optional)* Save your FreshTomato settings under **Administration → Configuration → Backup**. Tomato64 can't import them, but you'll want them if you return to FreshTomato.

5. *(Optional)* If you use JFFS, copy anything you need out of `/jffs`. **The bridge build wipes JFFS.**

## Step 2: Install the bridge build (FreshTomato → bridge)

1. Go to **Administration → Upgrade**.
2. Make sure **"Erase all data in NVRAM" is NOT ticked**.
3. Select the bridge `.trx` (the file with `T64bridge` in its name) and click **Upgrade**.
4. Wait for the router to come back, about 3 minutes.

### Check that the copy was made

Do not continue to Step 3 until you have checked this. Log in over SSH again and run:

```sh
cat /tmp/t64-bridge.log
```

You should see:

```
factory board_data copied to 0x7E00000
```

The version under **Status → Overview** should also contain `T64bridge`.

> [!WARNING]
> If the log says **"failed to copy"** or **"no valid board_data found"**, stop here and ask for help. Your router is still safe on the bridge build.

You can also compare the copy against your backup:

```sh
for p in board_data board_data_orig; do
  n=$(grep "\"$p\"" /proc/mtd | cut -d: -f1)
  md5sum /dev/${n}ro
done
```

Both checksums should match the `board_data.bin` checksum from Step 1.

## Step 3: Install Tomato64 (bridge → Tomato64)

1. Go to **Administration → Upgrade** on the bridge build. There is no erase option on this build.
2. Select `netgear-r7000.trx` (about 78 MB) and click **Upgrade**.
3. **Wait about 10 minutes, and do not power off the router.** For several minutes the router looks dead while it writes the image and the bootloader checks it. The first Tomato64 boot also sets up its storage.

Tomato64 starts with factory defaults:

| | |
|---|---|
| Web UI | `http://192.168.1.1` |
| Username / password | `root` / `admin` |
| WiFi | radios up, unconfigured |

> [!NOTE]
> **The PC can't reach `192.168.1.1`?** If you set the static address from [Before you start](#before-you-start-give-your-pc-a-static-ip-address), this shouldn't happen. With DHCP, Windows often drops to a self-assigned `169.254.x.x` address while the router is booting, and only tries again about 5 minutes later. Wait, or speed it up in one of these ways:
>
> - run `ipconfig /renew` in a command prompt
> - unplug and replug the network cable
> - disable and re-enable the network adapter
>
> This also happens after a normal reboot.

When you're done, switch your PC back to automatic (DHCP) addressing.

Tomato64 uses the **same MAC addresses as FreshTomato** for LAN, WAN and WiFi. DHCP reservations on your upstream router therefore keep working, and your WAN usually gets the same IP address as before.

## Normal operation

- **A reboot takes about 3 minutes.** Most of that time the router is still in Netgear's bootloader, before Tomato64 starts. Tomato64 itself is ready about 30 seconds after it starts.
- **Do not hold the reset button for 30 seconds while powering on** (the old "30/30/30" trick). This erases the bootloader's settings, and on Tomato64 the router then loses its MAC addresses and WiFi. See [Troubleshooting](#troubleshooting) if it happens.
- Tomato64's own **factory reset** (in the web UI) is safe. It only resets Tomato64's settings.

## Going back to FreshTomato

Everything is done from the web UI.

1. **Tomato64 → bridge:** in Tomato64, go to **Administration → Upgrade**, select the bridge `.trx` and upgrade. This wipes Tomato64's settings. Wait for the bridge to boot.
2. **Check the restore.** Over SSH on the bridge:

   ```sh
   cat /tmp/t64-bridge.log
   ```

   You should see:

   ```
   board_data restored to 0x2200000 from the copy at 0x7E00000
   ```

   The bridge has now put board_data back in its original place.
3. **Bridge → stock FreshTomato:** on the bridge, go to **Administration → Upgrade**, select a stock FreshTomato R7000 `.trx` and upgrade.

You are now back on a normal FreshTomato installation, and the bootloader sees its original board_data again. If you enable JFFS on stock FreshTomato, it overwrites the spare copy at the end of the flash. That's fine at this point, because board_data is back in its original place. The bridge makes a fresh copy the next time you install it.

> [!IMPORTANT]
> Always go **through the bridge build** when leaving Tomato64. Don't flash stock FreshTomato directly from Tomato64. Stock FreshTomato does not restore board_data, and its JFFS area overlaps the spare copy.

## Emergency recovery with nmrpflash

Use this if Tomato64 does not boot, or its web UI can't be reached. The R7000's bootloader listens for Netgear's NMRP recovery protocol for a few seconds on **every** boot, so this works whatever state the firmware is in.

1. Connect your PC to a **LAN** port and power the router **off**.
2. Find your network interface:

   ```sh
   nmrpflash -L
   ```

3. Start nmrpflash with the **bridge recovery `.chk`** (the file with `T64recovery` in its name):

   ```sh
   nmrpflash -i <interface> -f <T64recovery file>.chk
   ```

4. Power the router **on**. nmrpflash uploads the image, and the router flashes it and reboots. Power-cycle it if it doesn't reboot by itself.

The router boots into the bridge build. The bridge restores board_data and repairs the router's NVRAM. From there you can reinstall Tomato64 (Step 3) or return to FreshTomato.

> [!NOTE]
> Use the `T64recovery` `.chk` for any router that has had Tomato64 installed. The bootloader compares the image's board ID with what is stored where board_data used to be, and on a Tomato64 router that area holds Tomato64 data. The recovery `.chk` is built to match it. A normal FreshTomato `.chk` is only accepted if the original board_data is still in place.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| PC can't reach `192.168.1.1` after install or reboot | Windows' DHCP retry (see Step 3) | Use the [static address](#before-you-start-give-your-pc-a-static-ip-address). Otherwise wait up to 5 minutes, run `ipconfig /renew`, or replug the cable. |
| Router seems dead for several minutes after installing Tomato64 | First boot after install is slow | Wait 10 minutes before doing anything |
| WiFi missing and/or LAN MAC is `00:ff:ff:ff:ff:ff` | Bootloader settings were erased (long reset-button hold at power-on, or NMRP "restore defaults") | Install the bridge `.trx` from Tomato64's upgrade page, or nmrpflash the `T64recovery` `.chk`. The bridge rebuilds the MAC addresses and WiFi calibration from its copy of board_data. Then reinstall Tomato64. |
| Bridge says `nvram erase refused` | No valid board_data copy exists, so erasing would permanently lose the MAC addresses and calibration | Use **Restore default router settings** instead, which is safe |
| Bridge log says `failed to copy` or `no valid board_data found` | Copy could not be made, or board_data is already damaged | Stop and ask for help. Keep your Step 1 backup safe. |
| Upgrade page warns the filename doesn't match | Older Tomato64 builds only accepted Tomato64 file names | Check you selected the right file, then confirm. Newer builds accept FreshTomato R7000 file names. |

## Technical details

<details>
<summary>Flash layout</summary>

| Range | Stock FreshTomato | Bridge build | Tomato64 |
|---|---|---|---|
| `0x0000000`–`0x0080000` | `boot` (CFE bootloader) | `boot` | `boot` |
| `0x0080000`–`0x0200000` | `nvram` (bootloader settings) | `nvram` | `nvram` |
| `0x0200000`–`0x2200000` | `linux` (32 MB) | `linux` (124 MB, `0x200000`–`0x7E00000`) | `firmware`: kernel (8 MB) + UBI |
| `0x2200000`–`0x2240000` | `board_data` (factory) | `board_data_orig` (inside `linux`) | inside UBI |
| `0x2240000`–`0x7E00000` | `brcmnand` (JFFS) | inside `linux` | inside UBI |
| `0x7E00000`–`0x7E40000` | (inside JFFS) | `board_data` (the copy) | `board_data` (found by its `MPFR` signature) |
| `0x7E40000`–`0x7FE0000` | (inside JFFS) | `brcmnand` (JFFS, about 1.6 MB) | (inside `board_data`, unused) |
| `0x7FE0000`–`0x8000000` | `crash` | `crash` | (inside `board_data`, unused) |

</details>

<details>
<summary>What the bridge build does on every boot</summary>

- If the copy at `0x7E00000` is missing and the original at `0x2200000` is valid, it **copies** the original.
- If the original is missing and the copy is valid, it **restores** the original. It only does this after checking that the running firmware ends below `0x2200000`.
- It repairs `board_id`, the LAN MAC address and the WiFi calibration in the bootloader's NVRAM if they are missing or wrong.
- It sets `bypass_board_id=1`, so the bootloader's recovery accepts FreshTomato images.

Everything it does is logged to `/tmp/t64-bridge.log`.

</details>
