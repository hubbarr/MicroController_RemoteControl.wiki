# Welcome to the MicroController_RemoteControl wiki!

## Project Overview
Create and design a basic simple remote.

In this project I will be demoing how to use an Arduino board to imitate a remote control. To show the LED flashing I have used a basic LED in place of an IR LED so that you can see the light pulses. 

I am imitating RC5 protocol which sends light bursts in forms of hex numbers, each hex number has its own button defined in the protocol. I am using the channel up button hex code in my code but any button hex code can be easily substituted. 

Schematics for Arduino and Remote Controller

![](https://github.com/hubbarr/MicroController_RemoteControl/blob/master/IMG_2747.JPG)

https://www.youtube.com/watch?v=g78fEnQIMiM

### Considerations
* Using RC5 protocol
* Using an external library IRremote.h to handle protocols
* Library and sample code can be found at http://www.righto.com/2009/08/multi-protocol-infrared-remote-library.html


