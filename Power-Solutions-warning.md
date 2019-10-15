**The Power Solutions board works great except for one thing:**<br>
If the spindle controller is powered up before the high voltage supply is turned on the drive will start the motor and it will shudder and shake. Not only is this bad for the motor, but could potentially be dangerous when your machine starts up. I have went through several scenarios working with this controller and the only for sure way to start it up safely is to follow these steps.<br>
**1. Power the high voltage side of the driver FIRST!**<br>
2. Now the spindle controller can be powered on.<br>

I have changed the start up code to hold the direction line high for about 1ms which is what the control needs to decide which direction to run. If the direction line is not held in a high state first the drive seems to be stuck in a state of not knowing which direction to run and the motor will shudder. I am powering a 5hp dc motor with 150vdc, and something like that happening is NOT fun!