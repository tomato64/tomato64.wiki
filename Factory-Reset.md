## Factory reset in the Web Interface
You can factory reset in the Web Interface by navigating to **Administration -> Configuration**

![Clearing nvram](https://github.com/tomato64/tomato64/assets/2523667/a14aa4cb-50d4-4bc1-afaa-8adeae25ce36)

## Factory reset from the Terminal
If you've lost access to the Web Interface, you can also Factory reset from the command line.  This can be done either over ssh, or by connecting a monitor and keyboard to your device (if it has a display output).  

Run command `rm /nvram/*`