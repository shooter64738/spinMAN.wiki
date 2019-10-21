[Warning regarding the power solutions motor driver!](https://github.com/shooter64738/spinMAN/wiki/Power-Solutions-warning)
# General:<br>
This project was inspired after long searches to find a decent spindle driver that was AFFORDABLE. There are servo based solutions out there that are turn-key but didn't interface to motion controls like grbl very well. That has inspired me to create the spinMAN project. 
This firmware is best suited using a power solutions motor controller. Some features may not work correctly or be available with other drivers. 
### A note on encoders - 
I am using a 100ppr (400cpr) quadrature encoder, with reliable rpm and position sensing up to 4000rpm. I have not been able to test further, but mathematically I should be able to get 6200rpm before failing. If you wish to use a high count encoder, or run a higher rpm, I recommend you use the SAMD21 version of the firmware.

**Connections:** <br>
Wiring instructions for various board types:
1. [Atmel 328P (Arduino UNO and Arduino NANO)](https://github.com/shooter64738/spinMAN/wiki/1.-Atmel-328P-Wiring)
2. Atmel SAMD21 ARM (Arduino ZERO)
3. Atmel 2560 (Arduino Mega2560)

**Motor Drivers:**<br>
Power Solutions<br>
Generic