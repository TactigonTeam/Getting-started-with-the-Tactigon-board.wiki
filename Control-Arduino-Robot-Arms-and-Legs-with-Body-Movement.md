# Overview

We used two Arduino base scales to control robot legs, two T-Skins to control arms, and a RPi. We made a special version of T-Skin: Fight!

https://youtu.be/VIEdCHmx1Ps 

# Introduction

Hard work and fun can match: we made a special version of T-Skin: Fight! We used two scales to control legs, two T-Skins to control arms. The system is powered by a Raspberry Pi 3 B+ as central unit, reading T-Skins data, Arduino based scales data and transmit with MQTT to a NodeMCU (ESP8266) as shield on each IronBoy (with Arduino Leonardo on his backpack). 3D Printed swords (Frostmourne lopoly) made the fight happen!

# Connecting Arduino UNO to Scales and Use Them to Move Legs

Serial Plotter used to show scales data

[battle1.mp4](https://github.com/wiki/download/attachments/35619053/battle1.mp4?version=1&modificationDate=1730716061202&cacheVersion=1&api=v2)
 
The scales are connected to Arduino UNO through 2 INA125 IC, as they read wheatstone bridges very well (at least for our purposes). They are connected to Analog Pins of Arduino UNO.

# Hardware Architecture

![immagine](https://github.com/user-attachments/assets/b68009dd-ed07-45ef-9690-426721838d03)

As said, this project involve a lot of components, from Arduino to Raspberry, from Scales to an Humanoid Robot!

![immagine](https://github.com/user-attachments/assets/37cfbc16-1bbd-4b2a-b3e6-ffd7bc525f3a)

The Raspberry Pi 3’s Bluetooth Low Energy is used to communicate with 2 T-Skins weared on the hands, to control the humanoid robot’s arms, and make him move.

The 2 scales used, are connected to an Arduino UNO, with two INA125 IC to read the load cells bridges. This Arduino is connected to Raspberry Pi using USB cable (Serial).

The NodeMCU is connected to the Raspberry Pi over WiFi (the Raspberry Pi is configured as HotSpot) and communicate to Arduino Leonardo over Serial Port.

![immagine](https://github.com/user-attachments/assets/30b2a5aa-77c5-4bcc-9f13-01f4d75184fe)

# Software Architecture

Each device is running a different piece of software, but everything is connected.

**Raspberry Pi** runs a Python Script which handles Bluetooth Low Energy communication with 2 T-Skins, reads Scale’s data from Arduino UNO over Serial, packets this data into an MQTT message, and publish it into different ironboy/ subtopics. The MQTT Broker, mosquitto, is running on the Raspberry Pi itself.

We have a subtopics for each arm, each leg and a “jolly” subtopic for status purpose.

![immagine](https://github.com/user-attachments/assets/bfce8b06-b642-4927-bcc2-c604e41d0891)

Each device is binded to a different thread: T1 and T2 connects to 2 T-Skins, handling hands movements, while T3 reads Scales data from Serial Port.

Each thread publishes gathered data to the specific MQTT topic.

**Right Hand T-Skin** handles the status: Arms control or Walk. Since balance is still a trouble we prefer to walk OR move hands. This state is handled by pushing button 4 on the Right Hand T-Skin.

**Left Hand T-Skin** is used only when Arms control state is enabled. By using Tactigon Libraries to get Euler’s Angles we translate hand positions to arms positions.

The **Arduino UNO** reads the Scales with two INA125 IC, each capable of reading a wheatstone bridge made of load cells, as our scales. The Arduino Sketch makes a calibration with no load, full load and balanced load and stores data in EEPROM to avoid recalibration during future usages.

![immagine](https://github.com/user-attachments/assets/522b020d-b8dd-49e8-9cf2-8b29ef875c5e)

**NodeMCU ESP8266**‘s Firmware will subscribe to ironboy/# MQTT topic and send data over serial port to Arduino Leonardo to control the humanoid robot movements with received data.

The **Arduino Leonardo**, mounted on the IronBoy’s backpack, gets this data from the serial port, parses it and move arms and legs servos by using received informations.

![immagine](https://github.com/user-attachments/assets/db6f3a18-0c14-4828-86ac-0ddb49afd913)

# Conclusions

Well, now we control arms and legs of our humanoid robot. We could push it further by using more Tactigon on the arms, like our previous [How to make Shadow Robot Arm](https://thetactigon.org/arduino-robot-arm-follow-your-movements-with-tactigon/) Project! In this way our movement won’t be interpolated anymore, but the robot will move arms as we do!


