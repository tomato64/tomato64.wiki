# 🍅 Welcome to the Tomato64 Wiki

Tomato64 brings Tomato firmware to modern x86_64 and ARM64 hardware.

📋 **[Release notes & changelog](https://www.linksysinfo.org/index.php?threads/tomato64-releases.78390/)**

---

## 📥 Installation

### 🖥️ x86_64 (PCs, mini PCs, VMs)

| Guide | |
|---|---|
| [Install / run from the live CD image](Installation-running-from-the-live-cd-image) | Try it or install from a bootable ISO |
| [Install on Proxmox](Installation-on-Proxmox) | Run Tomato64 as a virtual machine |
| ↳ [Notes for running in a VM](https://github.com/tomato64/tomato64/wiki/Notes-for-running-in-a-VM-(Forbidden-Router)) | VM-specific tips |
| ↳ [Notes for using VLANs](https://github.com/tomato64/tomato64/wiki/Notes-for-using-vlans) | VLAN setup in a virtualized install |
| [Install to a bootable flash drive](https://github.com/tomato64/tomato64/wiki/Installation-to-Bootable-Flash-Drive) | Run from USB |
| [Post install](https://github.com/tomato64/tomato64/wiki/Post-Install) | Steps to finish after any x86_64 install |

<br>

### 📡 Routers - Hardware Compatibility Matrix


| Make/Model | CPU | RAM | Storage | Ports | WiFi | Guides |
|---|---|---|---|---|---|---|
|**Banana Pi**<br>BPI-R3|4x2GHz|2GB|·128MB SPI NAND<br>·32MB NOR<br>·8GB eMMC<br>·MicroSD slot<br>·M.2 2280 slot<br>·1x USB 2.0|<sub>🟣<br>🟠<br>🔵🔵🔵🔵</sub>|AX6000|·[Installation instructions](https://github.com/tomato64/tomato64/wiki/Banana-Pi-BPI%E2%80%90R3)<br>·[Move install to NVMe](https://github.com/tomato64/tomato64/wiki/BPI%E2%80%90R3-%E2%80%90-Move-root-filesystem-to-nvme-storage)|
|**Banana Pi**<br>BPI-R3 Mini|4x2GHz|2GB|·128MB SPI NAND<br>·8GB eMMC<br>·M.2 2230 slot<br>·2x USB 2.0<br>·1x USB 3.0|<sub>🔴🔴</sub>|AX3000|·[Install to eMMC](Banana-Pi-BPI%E2%80%90R3-Mini)<br>·[Modify the fan curve](Modifying-the-Fan-Curve)<br>·[NAND recovery](Banana-Pi-BPI%E2%80%90R3-Mini-%E2%80%90-Recovery-procedure)|
|**FriendlyElec**<br>NanoPi R5S|4x2GHz|2/4GB|·8GB/32GB/64GB eMMC<br>·MicroSD slot<br>·M.2 2230 slot<br>·2x USB 3.0|<sub>🔴🔴<br>🔵</sub>|via USB|·[Installation instructions](https://github.com/tomato64/tomato64/wiki/NanoPi-R5S)|
|**FriendlyElec**<br>NanoPi R6S|·4x2.4GHz<br>·4x1.8GHz|4/8GB|·1x USB 2.0<br>·1x USB 3.0|<sub>🔴🔴<br>🔵</sub>|via<br>M.2/USB|·[Installation instructions](https://github.com/tomato64/tomato64/wiki/NanoPi-R6S)|
|**FriendlyElec**<br>NanoPi R76S|4x2GHz|3/4/16GB|·1x USB 3.2|<sub>🔴🔴</sub>|via USB|·[Installation instructions](https://github.com/tomato64/tomato64/wiki/NanoPi-R76S)|
|**GL.iNet**<br>GL-MT3600BE (Beryl 7)|4x2GHz|0.5GB|·512MB NAND<br>·1 x USB 3.0|<sub>🔴🔴</sub>|BE3600|·[Installation instructions](https://github.com/tomato64/tomato64/wiki/GL.iNet-GL%E2%80%90MT3600BE-(Beryl-7)-Installation-Instructions)|
|**GL.iNet**<br>GL-MT6000 (Flint 2)|4x2GHz|1GB|·8GB eMMC<br>·1x USB 3.2|<sub>🔴🔴<br>🔵🔵🔵🔵</sub>|AX6000|·[Install from OEM recovery web interface](https://github.com/tomato64/tomato64/wiki/GL.iNet-GL%E2%80%90MT6000-(Flint-2)-Installation-Instructions)|
|**GL.iNet**<br>GL-BE14000 (Flint 4)|4x1.8GHz|2GB|·64GB eMMC<br>·1x USB 3.0<br>·1x USB-C|<sub>⚪<br>⚫<br>🔴🔴🔴🔴<br>🔵🔵🔵🔵</sub>|BE14000|·[Install from OEM recovery web interface](https://github.com/tomato64/tomato64/wiki/GL.iNet-GL%E2%80%90BE14000-(Flint-4)-Installation-Instructions)|
|**Netgear**<br>R7000|2x1GHz|0.25GB|·128MB NAND<br>·1x USB 2.0<br>·1x USB 3.0|<sub>🔵🔵🔵🔵🔵</sub>|AC1900|·[Installation instructions](https://github.com/tomato64/tomato64/wiki/Netgear-R7000-Installation-Instructions)|
|**Tenda**<br>BE12 Pro|4x2GHz|0.5GB|·128MB NAND|<sub>🔴🔴<br>🔵🔵🔵</sub>|BE7200|·[Installation instructions](https://github.com/tomato64/tomato64/wiki/Tenda-BE12-Pro-Installation-Instructions)|

| RJ45 | SFP+ |
|---|---|
| <sub>⚪</sub> 10Gbps | <sub>⚫</sub> 10Gbps |
| <sub>🔴</sub> 2.5Gbps | <sub>🟣</sub> 2.5Gbps |
| <sub>🔵</sub> 1Gbps | <sub>🟠</sub> 1Gbps |
---

## 🛠️ Using Tomato64

📖 Every page of the web interface is documented on the **[Tomato64 wiki](https://tomato64.org/wiki/)** (the **Wiki** link at the top of each page in the web interface opens the matching page).

- 🔄 [Upgrade](Upgrade)
- 📶 [Set up Wi-Fi (access point with Tomato64 & Proxmox)](Setup-a-Wireless-Access-Point-using-Tomato64-&-Proxmox)
- ♻️ [Factory reset](https://github.com/tomato64/tomato64/wiki/Factory-Reset)
- 🐳 [Docker](https://tomato64.org/wiki/docker-stacks) (on the Tomato64 wiki)
- 🔒 [Root filesystem: read/write or read-only](https://github.com/tomato64/tomato64/wiki/root-filesystem-read-write-or-read%E2%80%90only)
- 🏷️ [Change network interface names](https://github.com/tomato64/tomato64/wiki/Changing-the-network-interface-names)

---

## ❓ Need help?

See **[Getting help](https://github.com/tomato64/tomato64/wiki/Help-%E2%80%90-how-to-get-it)** for where to ask questions and how to report problems.