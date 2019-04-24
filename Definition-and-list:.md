Define the project:

* Simple way of controlling and fetching data about my caravan
* PRIO1 - Temperature + Humidity
* PRIO 2 - Control function via app 
* PRIO 3 - External control via Relay
* PRIO 4 - Current, do not want to drain the battery
* PRIO 5 - Motionsensor activates an camera that will film for 3 minutes
* PRIO 6 - Canbus extension? I want to send a canbus signal to my car that all lamps are OK, so that i can switch them to LED. 
* PRIO 7 - Temperaturecontrol once caravan is in use, turn on/off heater for heat and fans for circulation/"cooling". 

This list will probably be extended once i learn how much of this i can squeeze into one ESP32. 






* All hardware should be 12VDC max input. 


* Hardware:
ESP32 Devkit v.1 (vroom wifi chip)
DHT11
4xrelay output card
MicroSDCard reader 
Motionsensor 
+Whatever i need for the camera + canbus function

Fans:
Computerfans of different size, unfortunately only 3-pin so needs voltage regulation for RPM control

LED:
Led lightstrip will be mounted behind the curtons to give "cozy light"
Spotlights in ceiling for a brighter future :) 

Power:
12VDC stepdown reducer to 5v for the ESP32 and sensors
12VDC as output voltage to all external sensors/equp. 

Comming from:
12VDC battery, or
Battery charger from 230v and battery


