***At this time it's recommended to use the latest nightly build.***

**Before following this guide you'll need to have installed Proxmox and setup the bridges you wish to use for your Wan and Lan connections.**

**There are two ways you can add network interfaces to your Tomato64 VM.**
1. **You can create a bridge in Proxmox and add 1 or more interfaces to the bridge. Then add the bridge to your Tomato64 VM.**
    * Each bridge will act as a single interface in the Tomato64 VM, so adding multiple interfaces to a single bridge is essentially creating a switch. 
    * In this mode you will only see "Auto" when viewing Ethernet Ports State as the network device(s) are behind the bridge.
2. **You can add a network interface using hardware passthrough. Your hardware needs to support this and it needs to be enabled in the BIOS and also in your bootloader.**
    * In hardware passthrough mode the whole network interface is passed to the VM, giving it complete control and direct access.
    * In this mode the Tomato64 VM will be able to correctly report the Ethernet Ports State.
    * In this scenario only one network interface can be assigned to a "virtual" port in Tomato64. If you want more than one wired device on this network then you'll need to plug a switch into that port.

**The guide below assumes you are using bridges and as they are supported in every scenario, but you may also opt for hardware passthrough.**


**You will also need at least 2 network interfaces to run Tomato64 as a router.**

Click on `Create VM`  

Give you VM a name

![270195747-6f87fcd4-fe3e-49a0-90fc-e8b4540e4bf3](https://github.com/tomato64/tomato64/assets/2523667/2b67f8c2-ca27-4b11-9247-d260de3aedad)
<br>
<br>
<br>
Select `Do not use any media`

![247395156-0a33d62d-e211-4b2b-abdf-8cacb335e6f8](https://github.com/tomato64/tomato64/assets/2523667/8ebceaad-7940-4292-a561-d03a7bc1bb6a)
<br>
<br>
<br>
Change `BIOS:` to `OVMF (UEFI)`  
Select location for `EFI Storage`  
Unselect `Pre-Enroll keys:`

![247395661-5b335a7a-7a60-442a-a32c-f0fd52df2169](https://github.com/tomato64/tomato64/assets/2523667/30bac948-aeaf-464d-9987-1d2a96c9da1f)
<br>
<br>
<br>
Click `Next` on the `Disk` tab.

![247396204-be48e25f-1b57-4cca-8da2-027d5a29f739](https://github.com/tomato64/tomato64/assets/2523667/feb1f728-6b6f-4312-8327-5bed138870f4)
<br>
<br>
<br>
Give the VM the desired amount of Cores.

![247396455-a26f6578-8bfc-4ee7-b07b-ab6fb7c6807a](https://github.com/tomato64/tomato64/assets/2523667/5cfa840a-1e84-4496-ae37-4db827ac1489)
<br>
<br>
<br>
Give the VM the desired amout of Memory.

![247396629-2aba794b-f81a-428d-b91c-c4f38aa8bbd4](https://github.com/tomato64/tomato64/assets/2523667/676845c1-d12a-4e2d-803d-8c2060fe7d2f)
<br>
<br>
<br>
Select the `Bridge` for the Wan connection.  
Unselect the `Firewall` option.

![247396819-6fe754e6-cba7-465d-897f-b3ef214778f0](https://github.com/tomato64/tomato64/assets/2523667/a9765e5b-c289-4171-b21c-b82f65c1f305)
<br>
<br>
<br>
Click Finish

![247397181-88488418-b03e-4c9f-b927-a33a8c19a33d](https://github.com/tomato64/tomato64/assets/2523667/4afb5d47-3a9a-4e74-93b2-50ff2f419497)
<br>
<br>
<br>

Navigate to `100 (tomato64)` -> `Hardware`  
Click on `Hard Disk (scsi0)` and click `Detach` then `Yes`  
Click on `Unused Disk0` and click `Remove` then `Yes`

![247398706-c22b3f25-dbb6-4630-8cb2-7896351b5888](https://github.com/tomato64/tomato64/assets/2523667/71d037ab-142b-4daa-ae66-54152c5f95c0)
<br>
<br>
<br>

Click on `Add` -> `Network Device`  
Select the `Bridge` for the Lan connection.  
Unselect the `Firewall` option then `Add`.

![247406785-b67d4ce4-a296-4dc7-a1b5-09b52e0cd047](https://github.com/tomato64/tomato64/assets/2523667/79e238d1-9df1-4c4d-aa9d-7fc3892db255)
<br>
<br>
<br>

## Starting the VM and configuring it

Assuming the new VM ID is 100:

From the left-hand tree menu, select the newly created Virtual Machine ID 100

Click on the "Start" button in the contextual function bar, near the top of the window

Navigate to your proxmox `Console`

![247412872-04890059-8e7f-450d-aa31-842d428dbc44](https://github.com/tomato64/tomato64/assets/2523667/0fce1520-e87e-47c3-9b4c-0284765675be)
<br>
<br>
<br>

Run the following commands to 
* install unzip.  
* Download the latest tomato64 image with the correct url.  
* Unzip the image.  
* Import the image to our vm.

```
apt update
apt install unzip
wget https://tomato64.org/x86_64/.../tomato64.zip
unzip tomato64.zip
qm importdisk 100 tomato64.img local-zfs (substitute local-zfs with your appropriate storage)
```
```
apt update
apt install unzip
wget https://tomato64.org/x86_64/.../tomato64.zip
unzip tomato64.zip
qm importdisk 100 tomato64.img local-zfs (substitute local-zfs with your appropriate storage)
```
```
apt update
apt install unzip
wget https://tomato64.org/x86_64/.../tomato64.zip
unzip tomato64.zip
qm importdisk 100 tomato64.img local-zfs (substitute local-zfs with your appropriate storage)
```
```
apt update
apt install unzip
wget https://tomato64.org/x86_64/.../tomato64.zip
unzip tomato64.zip
qm importdisk 100 tomato64.img local-zfs (substitute local-zfs with your appropriate storage)
```

Navigate to `100 (tomato64)` -> `Hardware`

![247437633-4f7ce1bd-26d7-4d2a-9fcb-0e901af6b148](https://github.com/tomato64/tomato64/assets/2523667/8219505d-b5c7-494b-bb73-7da04549757a)
<br>
<br>
<br>

Double Click on `Unused Disk 0` then `Add`

![247443170-07a1358f-ab6d-4e5c-a6be-2f0fb33a29f2](https://github.com/tomato64/tomato64/assets/2523667/2bf532ed-ad36-48e4-b8ab-860f118e9a17)
<br>
<br>
<br>

Click on `Disk Action` -> Resize.  
Enter the desired amount to increase the disk size, then click `Resize Disk`

![247440327-c8c119a6-4203-44fa-94eb-4b0a65817b06](https://github.com/tomato64/tomato64/assets/2523667/ccee7d78-9dd1-46bb-ba14-28ca966d6e9c)
<br>
<br>
<br>

Navigate to `100 (tomato64)` -> `Options`

![247438214-b7007941-6ab5-421a-8a6e-ebdb8c4da8f0](https://github.com/tomato64/tomato64/assets/2523667/d24af5f2-5926-4ecd-a3fa-961e79642113)
<br>
<br>
<br>

Double Click on `Start at boot`, check `Start at boot`, then `OK`

![247438652-3809035f-3460-4c5c-ae8b-15392d931f60](https://github.com/tomato64/tomato64/assets/2523667/75f2827a-a6fc-40b5-b518-050a0a50dec0)
<br>
<br>
<br>

Double Click on `Boot Order`  
Drag `scsi0` to the top and enable it, and disable all other devices.

![247439355-67904a3d-d1aa-40aa-99da-eaa2699e1870](https://github.com/tomato64/tomato64/assets/2523667/a5ab4c58-9ad8-4dbb-9c1e-1dc189fdbf6b)
<br>
<br>
<br>

Double Click on `QEMU Guest Agent`  
Check `Use QEMU Guest Agent` then `OK`

![247441498-705d6404-8e14-477b-b7a3-5e6ebc7493be](https://github.com/tomato64/tomato64/assets/2523667/ac26c140-5fc7-43d3-8200-17e3d75d1e7c)

You can now start the VM.