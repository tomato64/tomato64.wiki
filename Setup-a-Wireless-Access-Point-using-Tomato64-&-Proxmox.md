Tomato64 doesn't support wireless interfaces yet, but you can still use your wireless interfaces "outside" of your Tomato64 VM and bridge them with Proxmox VM bridges vmbr(no). Since Proxmox run on Debian, it's pretty easy to get this setup with the hostapd package.

**If you've already created a bridge for the network on which you want your wifi, you can skip steps 2, 3 & 4 and just put the name of that bridge in step 6.**  
**If you've used hardware passthrough for all of your network interfaces for the network on which you want your wifi, then you'll need to follow step 2, 3 & 4.**

Step to create a AP bridged to Tomato64:

1. Shutdown your Tomato64 VM.

2. In Proxmode host, go to System > Network

![image](https://github.com/tomato64/tomato64/assets/82856111/c45943ae-d220-4e67-95d2-ebde5bc6d2f9)


3. Click the Create button and create a new Linux Bridge.
   You don't need to fill any information. Just click the Create button.

![image](https://github.com/tomato64/tomato64/assets/82856111/517d8280-2579-41c5-9e30-bfbea92e3e69)


4. Next, go to your Tomato64 VM Hardware and add the new bridge you just created vmbr(no) and uncheck the Firewall checkbox.

![image](https://github.com/tomato64/tomato64/assets/82856111/b9ce921b-c137-4e27-89ed-58f67ec6c1e9)


5. SSH into the Proxmox host or you can use the integrated Shell in your Proxmox host GUI, then enter those commands:
```
apt update
apt upgrade
apt install hostapd
systemctl unmask hostapd
systemctl enable hostapd
```

6. Now we need to configure hostapd. Use this command `nano /etc/hostapd/hostapd.conf` and then add the following to hostapd.conf :
```
country_code=CA
interface=wlp2s0
bridge=vmbr2
ssid=Tomato64
hw_mode=g
channel=11
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=test1234
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
```

The `interface` option need to be the wireless interface you want to use. 
The `bridge` option need to be the new Linux Bridge you created at step 3.
Change you country code, SSID and password according to your needs. More info on hostapd configuration can be found [here](https://wireless.wiki.kernel.org/en/users/documentation/hostapd).
Save and exit nano.​
 
 
7. Use `systemctl start hostapd` to start your access point.

8. Start your Tomato64 VM. By default the new "device" should be added to your br0 LAN. It will show and behave as a normal Ethernet port that you can manipulate in the Advanced > VLAN page. Tomato64 br0 will handle DHCP and DNS while Debian/Proxmox handle the AP and it's security.

![1695948697097](https://github.com/tomato64/tomato64/assets/82856111/e68d6a73-7068-4b7d-9976-1948ce583773)

