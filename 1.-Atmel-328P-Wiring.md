# Inputs: (From Motion Controller)

***

### Direction:
In velocity mode the direction pin  determines the direction of motor rotation. In position mode the direction is determined internally to get the the set point in the shortest distance.
<br>**Connections -**<br>
Direction - PINB0 (UNO/NANO pin D8)<br>

### Mode:
There are only 2 active modes at this time, but technically there are 4 modes selectable. <br>
0. Velocity - ModeA=low, ModeB=low
1. Position - ModeA=high,ModeB=low
2. Torque   - ModeA=high,ModeB=high
3. Invalid  - ModeA=low, ModeB=high
<br>**Connections -**<br>
ModeA - PINB1 (UNO/NANO pin D9)<br>
ModeB - PINB2 (UNO/NANO pin D10)<br>

### Enable:
If the enable pin is low, the drive will not activate.
<br>**Connections -**<br>
Enable - PINB3 (UNO/NANO pin D11)

### Encoder:
Use of a quadrature encoder will give both position and rpm.
<br>**Connections -**<br>
PhaseA - PIND2 (UNO/NANO pin D2)
PhaseB - PIND3 (UNO/NANO pin D3)

***

# Outputs: (To Motor Controller)
### Direction:
In forward direction, Forward pin is high and Reverse pin is low. In reverse direction, Reverse pin is high and forward pin in low. Brake mode is not user selectable, but is used internally for soft stops. In Brake mode both Forward and Reverse pins are held high to prevent the motor from hard stops when the PWM signal drops.
<br>**Connections -**<br>
Reverse - PINB4 (UNO/NANO pin D12)<br>
Forward - PINB5 (UNO/NANO pin D13)<br>
<br>**Connections -**<br>

### Signal (PWM):
100khz pmw signal that is PID controlled to produce a specific RPM.
<br>**Connections -**<br>
PWM/Output - PIND6 (UNO/NANO pin D6)<br>
<br>**Connections -**<br>
