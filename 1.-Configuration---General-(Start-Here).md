# Settings and Configuration
**No need to change the source and re-compile to get different options!**<br>
There are several ways to configure this controller. If you open the source file [c_configuration.cpp](https://github.com/shooter64738/spinMAN/blob/master/src/c_configuration.cpp) you will find the load_defaults() method. EVERYTHING that is configurable for this controller will be here. There is NO NEED to download the source, change #define constants, compile and upload to your processor. You can simply adjust everything as needed through configuration settings. So lets cover all these options!
# First and foremost
To communicate with the controller, you will need a terminal program running on your host device (pc, tablet, phone, etc) that will send plain txt (all fo them do that I know of) and can send a CR (carriage return) or CR/LF (carriage return/linefeed sequence) when enter is pressed.
## Entering 'Settings' mode
Set the controller into 'Settings' mode by connecting a usb cable to the control, start up a terminal program and type 'SET' and press enter.
## Exiting 'Settings' mode
Set the controller back to a control mode mode by typing 'EXIT' and press enter.
## Adjusting the settings
### [Encoder configuration](https://github.com/shooter64738/spinMAN/wiki/Configuration---Encoder)
To configure the encoder type 'ENC' and press enter. Follow the [Encoder configuration](https://github.com/shooter64738/spinMAN/wiki/Configuration---Encoder) link for details.

