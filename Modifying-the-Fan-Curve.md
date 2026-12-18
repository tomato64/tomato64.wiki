> [!NOTE]
> The fan curve can now be changed in the web interface under **Administration → Fans**, and the changes are kept across reboots. See https://tomato64.org/wiki/admin-fans. The manual method below still works.

It's possible to adjust the fan speed curve on the BPI-R3 Mini by adjusting the few "trip points".  
The device for the most part stays pretty cool, enough that the fan hasn't turned on that I ever noticed.  
Even when it does cross the first trip point the speed of the fan is inaudible. These are the current trip points.

* Trip Point 0 - 125° C
* Trip Point 1 - 120° C
* Trip Point 2 - 115° C
* Trip Point 3 - 85° C
* Trip Point 4 - 60° C

If you hit Trip Point 0 the device will very quickly shut down, so be cautious and don't set it too low

The following commands show how to adjust the Trip Points.  
The temperatures in the examples are what the device is already set at, so adjust as desired.  
Multiply your desired Trip Point Temperature (in Celsius) by 1000.

```
echo 125000 > /sys/class/thermal/thermal_zone0/trip_point_0_temp
echo 120000 > /sys/class/thermal/thermal_zone0/trip_point_1_temp
echo 115000 > /sys/class/thermal/thermal_zone0/trip_point_2_temp
echo 85000 > /sys/class/thermal/thermal_zone0/trip_point_3_temp
echo 60000 > /sys/class/thermal/thermal_zone0/trip_point_4_temp
```
You can place the commands in Administration -> Scripts -> Init