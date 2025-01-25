### Explanation:
In my scenario I have four(4) ethernet interfaces, eth0-3, which are also labeled on the side of the enclosure. Interfaces eth0, eth1, and eth2 I hardware passthrough to the VM. For eth3 I've attached it to Proxmox bridge vmbr0 and added vmbr0 as a network device to my VM.  I want to preserve the ordering of the interfaces in the VM so they match up the labels on the enclosure.  I'll also note I wanted to hardware passthrough eth0 so I can see the link speed of the WAN port in Tomato64. I also want eth3(vmbr0) to be a member of the Lan, and make the proxmox gui accessible from the Lan side with an IP address within the Lan range.

When you do a mix of hardware passthrough for some interfaces and attaching Proxmox bridges for others, the Proxmox bridges are the first ethernet interfaces in the VM, and the hardware passthrough interfaces come after. In my case.  
eth3 -> eth0 in VM  
eth0 -> eth1 in VM  
eth1 -> eth2 in VM  
eth2 -> eth3 in VM  

So far I haven't seen a way within proxmox to have fine grained control over which interfaces show up first in the VM when using a mix of hardware passthrough and proxmox bridges.

This may also be useful for assigning names to USB network devices. Typically the kernel will consistently bring up network interfaces in the same order, but depending on how USB devices are brought up, I wonder if they might not be as consistent.

To deal with these scenarios I've added the `ifrename` utility to Tomato64 that can rename/reorder the interfaces before brining them up.  

### How-to
To do this you need to create file `/rom/etc/iftab`  
This is the format ifrename expects and is pretty self explanatory.  Just match the mac address to the name you want to call the interface.
```
eth0 mac A8:B8:E0:02:27:89
eth1 mac A8:B8:E0:02:27:8A
eth2 mac A8:B8:E0:02:27:8B
eth3 mac BC:24:11:0C:B7:D2
```
For vlan functionality to work properly, it's very important that the mac addresses for each interface stored in nvram match the actual interface. Since we're shuffling around the interfaces we need those nvram values to be set correctly. The surefire method I used is the following.
```
rm -rf /nvram/*
fast-reboot
```
This will wipe the nvram completely and forces all values including mac addresses to be reset up.

If you already have your router all setup, you can try this untested but should work method.
```
nvram set set_macs=0
fast-reboot
```