For vlans to work properly in Tomato64, the system needs to accurately know the mac addresses of all the network interfaces. At first boot all of this information is gathered and stored in nvram. If you do any hardware changes, add a nic, remove a nic, then this information becomes out of date and vlans may not work properly.

If hardware has changed, it's necessary to do a factory reset so all this information can be gathered again.

A less intrusive method you can try before a factory reset is "nvram set "set_macs=0" and perform a reboot.