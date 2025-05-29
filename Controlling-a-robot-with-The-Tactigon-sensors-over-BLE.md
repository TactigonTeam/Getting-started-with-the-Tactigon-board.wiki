# Overview

This post will show how to take advantages of The Tactigon’s BLE Central capabilities. We wanted to control our robot by using The Tactigon as a “3D steering wheel” controlling speed with pitch and steering with roll. We made so few changes in the Alphabot2 original Bluetooth example code and wrote a sketch for The Tactigon to connect to the robot’s BLE characteristic and write in wheels speeds.

# What we need

The Tactigon with a configured Arduino IDE Robot.

We used a 2 wheels robot with Arduino board and BLE radio interfaced with UART. Other kind of robots or custom ones can work as well.

Robot BLE MAC Address and Characteristic
**Fun**

# Gathering BLE MAC Address and Characteristic

After our environment is configured and our boards are ON, we need to gather BLE MAC Address and Characteristic. 

To do so we used a free android application called [BLE Scanner](https://play.google.com/store/apps/details?id=com.macdom.ble.blescanner).

![immagine](https://github.com/user-attachments/assets/9b668cd8-9aef-4275-b643-43c8e43246db)

Few seconds after the application should show the robot’s BLE:
