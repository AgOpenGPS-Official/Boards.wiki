# KEYA CANBUS motor

You can use this as a guide for installation:
https://discourse.agopengps.com/t/keya-canbus-motor-great-success-many-happy-etc/14174

https://youtu.be/ANboPyvSWBE

To order, the official link for the latest version of the steering wheel - direct from Keya themselves - is [here](https://www.aliexpress.com/item/1005006056791510.html).
If you're in Europe you might want to check [navisklep.pl](https://navisklep.pl/p/silnik-kierownica-keya/)
They'll supply with the 3 spoked wheel.

You need to specify when ordering which steering boss you require (and let them know if you require additional ones). Pay attention to the aliexpress link, the "View more" bit will list all the adapter types. NOTE: this list below might be out of date as more models are added, so look for this chart on the aliexpress link!!

![image](https://github.com/farmerbriantee/AgOpenGPS_Boards/assets/9885921/9aec74f7-da24-4508-84b4-9d8fe1250b03)

![image](https://github.com/farmerbriantee/AgOpenGPS_Boards/assets/9885921/9d2be3b0-48fe-4e11-8d20-3172a352e8e0)

Also, there is a newer motor with 12-pin connection but as far as I can see, it doesn't offer much over the 7-pin one at this time, we'll update this document when it's available.

Replacement connectors: https://www.aliexpress.com/item/1005002498869200.html

![image](https://github.com/farmerbriantee/AgOpenGPS_Boards/assets/9885921/6f209f82-9e35-4bca-b79f-99ddb0c9e41c)

Connections:
![image](https://github.com/farmerbriantee/AgOpenGPS_Boards/assets/3919203/e306cf92-c7bb-4557-98c5-d70ca5e3541d)
![image](https://github.com/farmerbriantee/AgOpenGPS_Boards/assets/3919203/e26425b4-02e4-4fb4-8e3b-83f05a84eef9)

You’ll be powering 12V to pin 1, and GND to pin2 - and don’t power this through the AOG board! Put it on its own supply with a big huge “OFF!” switch for safety.

Pin 6 (CANH) goes to pin 16 on ampseal and pin 7 (CANL) goes to pin 17.

You’ll need a modified firmware and while the hope is that this eventually goes to mainstream, at the moment it’s still considered as in-testing, so I haven’t submitted a PR to the main branch as yet.

You can find my modified firmware [here](https://github.com/lansalot/AgOpenGPS_Boards/blob/Keya/TeensyModules/V4.1/Firmware/AOG-Keya-CANBUS.hex) but make life easier by using the TeensyFlasher tool! [lansalot/AOGTeensyFlasher](https://github.com/lansalot/AOGTeensyFlasher/releases)