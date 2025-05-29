# Overview

As we saw in the previous articles ([Tutorial – How to control motor with The Tactigon – Part I – Hardware](https://www.thetactigon.com/how-to-control-motors-with-the-tactigon-one/) and [Tutorial – How to control motor with The Tactigon – Part II – Sketch](https://www.thetactigon.com/how-to-control-motors-with-the-tactigon-part-ii/)), The Tactigon can be connected and talk to a serial motor control board. We want to control motor over BLE, and in this article we’ll look at how to control the rover using a second Tactigon as controller, using pitch and roll to compute tracks’ speeds (called wheels speeds from now on), transmitting data over Bluetooth Low Energy.

# Sketch
The sketch running on the rover is the same one of the previous article. We will **look at** the one in **the controller**, since it’s the one that **does the math.**
## Motor Control over BLE

The Tactigon used as controller needs to run as **BLE Central Mode**. It will search for a BLE device with targetMAC as MAC Address and targetUUID as available UUID. In this way the controller can write in this characteristic computed tracks’ speed.

![immagine](https://github.com/user-attachments/assets/37cb634c-e1f7-4a30-81df-4c0124291bd0)


