# Danfoss valves

The original Danfoss solution was a 3-wire installation.

The danfoss valve was the original integrated autosteer valve. They’ve been used by Deere, Agco, CNH, etc.

It would have been the easiest way for a tractor manufacturer to add an autosteer valve, the valve is built right into the steer motor. No additional plumbing is required. If you have one of these, you do not need a Cytron, but your board must have the TC4227 (PCB4.1) chip installed. JLCPCB will fit these to version 4 builds if they're in stock at time of ordering them.

Instead of sending a typical left or right PWM signal down separate channels, what they do instead is energise (or unlock) the Danfoss with the right channel and send a varying PWM signal down the left channel, where 50% is straight ahead, approx 15-25% is full left and 75-85% is full right (this is part of the safety systems to prevent shorts and such like causing unintended movement). Saying it again, the LEFT output therefore steers both left and right. Gnd must also be supplied of course. You should not power the lock via a relay, but drive from the board.

![image](https://github.com/farmerbriantee/AgOpenGPS_Boards/assets/9885921/ac25fdce-33e1-40b9-a803-b92e75fb7898)

<img width="194" alt="image" src="https://github.com/farmerbriantee/AgOpenGPS_Boards/assets/9885921/051e4357-b3cd-44a2-9b95-198e7c64a064">



To use this configuration, your machine must have this kind of valve, you need the chip on the board and you need the jumpers positioned on the board at (picture).

<img width="423" alt="image" src="https://github.com/farmerbriantee/AgOpenGPS_Boards/assets/9885921/386ad61f-431d-4d1a-929e-58e817723f0f">

Sample Danfoss plug guide, but check with your module!!

![image](https://github.com/farmerbriantee/AgOpenGPS_Boards/assets/9885921/11b68304-39b4-4665-bc59-cc914634bb51)

## Identifying a Danfoss valve

![image](https://github.com/farmerbriantee/AgOpenGPS_Boards/assets/9885921/6e2f22f1-2e59-4bbe-bccb-f52c162fcfa2)

![image](https://github.com/farmerbriantee/AgOpenGPS_Boards/assets/9885921/9dc739db-a148-4004-9264-3844f1f7a8bc)



