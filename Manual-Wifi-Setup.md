Below is a sample configuration that sets up several ssids attached to different networks/bridges. There is a single **`config wifi-device`** for each radio that handles the channel and country, and a **`config wifi-iface`** for each (virtual)-wifi network that handles the ssid name, encryption type (WPA3/WPA2) and the wifi password. This config only shows **'sae'** encryption which is WPA3 only, but this can be changed to support other modes, along with a bevy of other options, using OpenWrt's [wireless config](https://openwrt.org/docs/guide-user/network/wifi/basic) as a guide. You could also install OpenWrt to help generate the wireless config if you wanted to as well.

The one deviation to the OpenWrt's generated config is that you need to remove the option network ... line and instead add option bridge 'br0' or whatever bridge you wish to attach the ssid to.

You will need to use a Nightly build from 10-23-2024 or later.
```
config wifi-device 'radio0'
        option type 'mac80211'
        option path 'platform/soc/18000000.wifi'
        option band '2g'
        option channel '1'
        option htmode 'HE40'
        option country 'US'
        option cell_density '0'

config wifi-iface 'default_radio0'
        option device 'radio0'
        option mode 'ap'
        option ssid 'Tomato64'
        option encryption 'sae'
        option key 'mypassword2'
        option ocv '0'
        option bridge 'br0'

config wifi-device 'radio1'
        option type 'mac80211'
        option path 'platform/soc/18000000.wifi+1'
        option band '5g'
        option channel '36'
        option htmode 'HE160'
        option country 'US'
        option cell_density '0'

config wifi-iface 'default_radio1'
        option device 'radio1'
        option mode 'ap'
        option ssid 'Tomato645'
        option encryption 'sae'
        option key 'mypassword5'
        option ocv '0'
        option bridge 'br0'

config wifi-iface 'wifinet2'
        option device 'radio0'
        option mode 'ap'
        option ssid 'wifinet2'
        option encryption 'sae'
        option key 'testtest'
        option ocv '0'
        option bridge 'br1'

config wifi-iface 'wifinet3'
        option device 'radio1'
        option mode 'ap'
        option ssid 'wifinet3'
        option encryption 'sae'
        option key 'wifiwifi'
        option ocv '0'
        option bridge 'br1'

config wifi-iface 'wifinet4'
        option device 'radio0'
        option mode 'ap'
        option ssid 'wifinet4'
        option encryption 'sae'
        option key 'wifiwifi'
        option ocv '0'
        option bridge 'br2'

config wifi-iface 'wifinet5'
        option device 'radio0'
        option mode 'ap'
        option ssid 'wifinet5'
        option encryption 'sae'
        option key 'wifiwifi'
        option ocv '0'
        option bridge 'br3'
```

Once you've generated your config save it to /opt/wireless  
  
Then run the following which you can also save to Administration -> Scripts -> Init to startup at boot.

```
mkdir -p /etc/config
touch /etc/config/network
cp /opt/wireless /etc/config/
start-stop-daemon -b -S -n ubusd -x /usr/sbin/ubusd
start-stop-daemon -b -S -n hostapd -x /usr/sbin/hostapd -- -s -g /var/run/hostapd/global
start-stop-daemon -b -S -n netifd -x /usr/sbin/netifd
```
It should then bring up your wifi interfaces. 5Ghz may take a minute if it is doing DFS scanning.

![wifi](https://github.com/user-attachments/assets/90611ecc-49e7-4325-84e9-0efb0e9e75b2)
