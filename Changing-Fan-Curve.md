It's possible to adjust the fan speed curve on the BPI-R3 Mini by adjusting the few "trip points".
For the most part the device stays pretty cool enough that the fan hasn't turned on that I ever noticed.  Even when it does cross the first trip point the speed of the fan is inaudible.

Trip Point 0 - 125° C
Trip Point 0 - 125° C
Trip Point 0 - 125° C

```
echo 125000 > /sys/class/thermal/thermal_zone0/trip_point_0_temp
echo 120000 > /sys/class/thermal/thermal_zone0/trip_point_1_temp
echo 115000 > /sys/class/thermal/thermal_zone0/trip_point_2_temp
echo 85000 > /sys/class/thermal/thermal_zone0/trip_point_3_temp
echo 60000 > /sys/class/thermal/thermal_zone0/trip_point_4_temp
```