# Overview

This series of articles will explain how to use The Tactigon’s integrated sensors and communication interfaces to create a simple gesture controller. A nice gesture controller tutorial to start coding with The Tactigon!
In this first article we’re going to learn how to use simple functions of The Tactigon to light up the integrated LEDs intercepting data from internal accelerometer.

# Used Libraries

This example uses few essential libraries:

•	tactigon_led.h

•	tactigon_IMU.h

## tactigon_led.h

This library is dedicated to integrated LEDs.

It exposes T_Led type, which instances are declared:

T_Led rLed, bLed, gLed;

In the void setup() function, LEDs are initialized using static fields offered by T_Led:
                                             rLed.init(T_Led::RED);
                                             gLed.init(T_Led::GREEN); 
                                             bLed.init(T_Led::BLUE); 

