# Netgear R7000: Installing Tomato64

> [!WARNING]
> **Disclaimer.** The procedure has been tested and is designed to be safe and reversible, but it is not risk free. You follow it at your own risk.

## Why the R7000 needs a special procedure

The R7000's flash chip is 128 MB. Netgear's bootloader (CFE) only gives the firmware 32 MB. Directly after that space sits a small, unit-specific block called **board_data**. It holds:

- your router's MAC addresses
- the WiFi radio calibration values
- the board ID and serial number

The bootloader reads board_data on every boot. **There is no other copy of it, and it cannot be re-created**, so you'll back it up before changing anything.

Tomato64 is about 78 MB, so it does not fit in the 32 MB space. It has to be written right over the board_data location. To do that safely, you first install a **migration build** of FreshTomato. It:

- makes a copy of board_data at the end of the flash, where Tomato64 will never write
- lets the web upgrade page write an image as large as Tomato64
- makes erasing NVRAM safe: after an erase, it restores the MAC addresses and WiFi calibration from its copy of board_data
- sets a bootloader option (`bypass_board_id`) so that Netgear's recovery tool keeps working
- puts board_data back in its original place when you return from Tomato64

## Downloads

All R7000 files are at **https://tomato64.org/files/NETGEAR-R7000/**:

| File | Where | Used for |
|---|---|---|
| `freshtomato-R7000-K26ARM-2026.4-T64migration-VPN-64K.trx` | [`migration/`](https://tomato64.org/files/NETGEAR-R7000/migration/) | The migration build: install it from FreshTomato or Tomato64 |
| `freshtomato-R7000-T64recovery-K26ARM-2026.4-T64migration-initial-64K.chk` | [`migration/`](https://tomato64.org/files/NETGEAR-R7000/migration/) | Emergency recovery with nmrpflash |
| `tomato64-netgear-r7000.trx` | the newest dated folder | Tomato64 |

To go back to stock FreshTomato you'll also need a FreshTomato R7000 `.trx` from [freshtomato.org](https://freshtomato.org/downloads/), and for emergency recovery, [nmrpflash](https://github.com/jclehner/nmrpflash).

## Installing Tomato64

Use a **wired** connection to a LAN port for every step.

1. **Factory reset FreshTomato:** Administration → Configuration → *Restore default router settings*. The router comes back at `192.168.1.1`.
2. **Give your PC a static address:** `192.168.1.200/24`, gateway `192.168.1.1`. The router reboots several times, and a fixed address avoids waiting for DHCP each time.
3. **Back up board_data** over SSH (`root` / `admin`), and keep the file safe, off the router:
   ```sh
   n=$(grep '"board_data"' /proc/mtd | cut -d: -f1)
   dd if=/dev/${n}ro of=/tmp/board_data.bin bs=128k
   md5sum /tmp/board_data.bin
   ```
   Then copy it to your PC with `scp -O root@192.168.1.1:/tmp/board_data.bin .` and check the checksum matches.
4. **Install the migration build:** Administration → Upgrade, select the `.trx` with `T64migration` in its name. Wait about 3 minutes.
5. **Confirm board_data is safe:** `cat /tmp/t64-migration.log` must include both of these lines:
   ```
   board_data at 0x2200000: OK
   board_data copy at 0x7E00000: OK
   ```
   On the first install you'll also see this line just above them:
   ```
   board_data backed up: 0x2200000 -> 0x7E00000
   ```
   **If either status line says `NOT VALID`, stop here and ask for help.**
6. **Install Tomato64:** Administration → Upgrade, select `tomato64-netgear-r7000.trx`. **Wait about 10 minutes and don't power off.** The router looks dead for several minutes while it writes the image and the bootloader checks it.
7. **Log in** at `http://192.168.1.1` (`root` / `admin`). Tomato64 starts with factory defaults and uses the same LAN, WAN and WiFi MAC addresses as FreshTomato.
8. **Switch your PC back** to automatic (DHCP) addressing.

## Going back to FreshTomato

Always go **through the migration build**. Don't flash stock FreshTomato directly from Tomato64: stock FreshTomato doesn't restore board_data, and its JFFS area overlaps the copy.

1. Give your PC the static address again (`192.168.1.200/24`).
2. **Tomato64 → migration build:** Administration → Upgrade, select the `T64migration` `.trx`. This wipes Tomato64's settings.
3. **Confirm the restore:** `cat /tmp/t64-migration.log` must include both of these lines:
   ```
   board_data at 0x2200000: OK
   board_data copy at 0x7E00000: OK
   ```
   On the first install you'll also see this line just above them:
   ```
   board_data restored: 0x7E00000 -> 0x2200000
   ```
   **If either status line says `NOT VALID`, stop here and ask for help.**
4. **Migration build → stock FreshTomato:** Administration → Upgrade, select a stock FreshTomato R7000 `.trx`.
5. Switch your PC back to DHCP.

## Emergency recovery (nmrpflash)

Use this if Tomato64 won't boot or its web UI can't be reached. The bootloader listens for [nmrpflash](https://github.com/jclehner/nmrpflash) on every boot.

1. Connect the PC to a LAN port and power the router **off**.
2. Find your interface with `nmrpflash -L`.
3. Run `nmrpflash -i <interface> -f <file>.chk` with the `.chk` that has **`T64recovery`** in its name.
4. Power the router **on**. It flashes the migration build and reboots; power-cycle it if it doesn't.
5. The migration build restores board_data and repairs NVRAM. From there, reinstall Tomato64 or go back to FreshTomato.

> [!NOTE]
> Once Tomato64 has been installed, a normal FreshTomato `.chk` is rejected by the bootloader. Use the `T64recovery` `.chk`, which is built to be accepted on these routers.

## Good to know

- **A reboot takes about 3 minutes.** Most of that is Netgear's bootloader; Tomato64 itself is ready about 30 seconds after it starts.
- **Windows with DHCP can take up to 5 minutes** to reconnect after a reboot. Use `ipconfig /renew` or replug the cable to skip the wait.
- **Don't hold the reset button for 30 seconds while powering on.** It erases the bootloader's settings. On Tomato64 that leaves the router with MAC `00:ff:ff:ff:ff:ff` and no WiFi. To fix it, install the migration build `.trx` (or nmrpflash the `T64recovery` `.chk`); the migration build rebuilds everything from its copy. Then reinstall Tomato64.
- Tomato64's own **factory reset** (in the web UI) is safe; it only resets Tomato64's settings.

## Technical details

<details>
<summary>Flash layout</summary>

| Range | Stock FreshTomato | Migration build | Tomato64 |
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
<summary>What the migration build does on every boot</summary>

- If the copy at `0x7E00000` is missing and the original at `0x2200000` is valid, it **copies** the original.
- If the original is missing and the copy is valid, it **restores** the original. It only does this after checking that the running firmware ends below `0x2200000`.
- It repairs `board_id`, the LAN MAC address and the WiFi calibration in the bootloader's NVRAM if they are missing or wrong.
- It sets `bypass_board_id=1`, so the bootloader's recovery accepts FreshTomato images.

Everything it does is logged to `/tmp/t64-migration.log`.

</details>
