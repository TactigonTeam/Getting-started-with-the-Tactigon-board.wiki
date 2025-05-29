# Overview

As we saw in the previous articles ([Tutorial – How to control motor with The Tactigon – Part I – Hardware](https://www.thetactigon.com/how-to-control-motors-with-the-tactigon-one/) and [Tutorial – How to control motor with The Tactigon – Part II – Sketch](https://www.thetactigon.com/how-to-control-motors-with-the-tactigon-part-ii/)), The Tactigon can be connected and talk to a serial motor control board. We want to control motor over BLE, and in this article we’ll look at how to control the rover using a second Tactigon as controller, using pitch and roll to compute tracks’ speeds (called wheels speeds from now on), transmitting data over Bluetooth Low Energy.

# Sketch
The sketch running on the rover is the same one of the previous article. We will **look at** the one in **the controller**, since it’s the one that **does the math.**
## Motor Control over BLE

The Tactigon used as controller needs to run as **BLE Central Mode**. It will search for a BLE device with targetMAC as MAC Address and targetUUID as available UUID. In this way the controller can write in this characteristic computed tracks’ speed.

![immagine](https://github.com/user-attachments/assets/37cb634c-e1f7-4a30-81df-4c0124291bd0)

Transmission happens 10 times per second:

![immagine](https://github.com/user-attachments/assets/3b9e1b93-4852-46e0-bb3d-70c9c8d08c31)

## Euler’s Angles

Since we’re going to use pitch and roll to drive the rover, we need euler’s angles.

qMeter.getQs() contains theese angles in rad, but we prefer degrees:

![immagine](https://github.com/user-attachments/assets/16c9de0e-f503-4044-b72b-40559346eacf)

We defined thrasholds for roll and pitch, in degrees:

![immagine](https://github.com/user-attachments/assets/34debb88-e09f-47b5-b8c6-b5454561649a)

The logic of the controller uses “speedWheel” as a common track speed, and “deltaWheel”, as the value to be added or subtracted to each wheel when turning.

There is also a “spin” position to let the rover turn in place.

![immagine](https://github.com/user-attachments/assets/7f03de98-52e8-4ea9-8fa2-345837dac89a)

![immagine](https://github.com/user-attachments/assets/1909160a-df96-4146-8624-42797016d1cf)

Now, we have to compute this values for our motor control board, as seen in previous article, it uses 1 to 127 for motor 1 and 128 to 255 for motor 2.

![immagine](https://github.com/user-attachments/assets/b94d72df-701c-4f9a-8a88-941ffe1874a3)

Buffer is filled with computed data, and sent 10 times at second (every 5 loop, and the seen code is executed at 50 Hz).

![immagine](https://github.com/user-attachments/assets/d5de15e8-17b5-40fb-aa7c-1704eae082cf)

![immagine](https://github.com/user-attachments/assets/14f48cb4-f3a0-4c51-a85c-f8ff591d4e0e)

# Conclusion

We can use The Tactigon as a controller, in this case for a rover, but other models can be controlled.  **Remember to download the source code below and [subscribe to our YouTube channel!](https://www.youtube.com/channel/UCMm7ZnfVJs8oVF_dsDpyTVw)**






