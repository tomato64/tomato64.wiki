## Remove unused interfaces
Tomato64 on x86_64 supports up to nine(9) interfaces.  
By default eth0 is the wan port and eth[1-8] are all lan ports attach to br0. This is done so all port are automatically up and working on new installations. If you don't have 9 ports you may in the console see some messages that look like `RTNETLINK answers: No such file or directory` and you may also see some errors in the log with `_ifconfig` in the message line.  

These are harmless, but to prevent them from showing up, navigate to `Advanced -> VLAN` and uncheck to remove any of the interfaces from any of the bridges that do not exist in your system, and save.

![advanced-vlan](https://github.com/user-attachments/assets/f55f227e-5cac-45e3-93fb-848a4d044d97)
