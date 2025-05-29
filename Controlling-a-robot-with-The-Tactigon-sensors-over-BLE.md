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

![immagine](https://github.com/user-attachments/assets/73ccb887-c13c-4e15-8462-185483e19f97)

As we see, all BLE devices around us are showed in this section. We need to write down the Waveshare_BLE MAC address: in this instance it is: 00:0E:0B:0C:4A:00.

By clicking on the CONNECT button we access to device’s informations as attribute, service and custom characteristic.

![immagine](https://github.com/user-attachments/assets/e8789720-c23e-4d83-b3bf-a652eec99c78)

Here we need to write down the CUSTOM CHARACTERISTIC UUID, in this case: 0000ffe1-0000-1000-8000-00805f9b34fb.

With this items we can set our Tactigon BLE to act as BLE Central in the setup() section of the code.

# The Tactigon sketch

## loop()

In this section we have the core of the sketch. At a frequency of 50Hz, we update quaternions and euler angles.

![immagine](https://github.com/user-attachments/assets/66de6e57-6568-45aa-856e-f6c9d80fd1f6)

Analizyng pitch angle provided by Tactigon library, we can determine steering radius by slowing internal wheel and accelerating external wheel.

![immagine](https://github.com/user-attachments/assets/7b162faf-ffc8-40c6-b716-91fdccd7a83a)

Analizying roll, instead, we can determine travel speed of the robot.

![immagine](https://github.com/user-attachments/assets/604af9ee-f469-43a1-88b9-503544af9eec)

With a sprintf we prepare the buffer to write in the characteristic.

![immagine](https://github.com/user-attachments/assets/5b5e52b4-4f34-4a41-bdd0-47867213e322)

# Robot sketch

Since our Bluetooth sends received data over UART, we get wheels speed directly in the serial buffer.

We have set robot pins as follows, all as output:

![immagine](https://github.com/user-attachments/assets/617b4d5c-ea52-4524-a130-b91073801486)

To parse the command we first read all the serial buffer and verify if it is longer than 0:

![immagine](https://github.com/user-attachments/assets/44c297b6-7b7b-48aa-9195-4a56612c193e)

If the command contains “Wh” we can so parse the string and gather leftSpeed and rightSpeed.

![immagine](https://github.com/user-attachments/assets/47dcce4f-21d0-46d1-b4ac-76b81d926765)

The direct_motor function assign the speed transmitted by The Tactigon to each wheel of the robot. 
By doing so The Tactigon will act as a virtual-steering wheel!

![immagine](https://github.com/user-attachments/assets/97c22b4f-96a9-466a-88e1-4357abfffde7)

# Final Considerations

This sketch shows a potential application of The Tactigon, with the BLE Central mode is possible to connect to existing BLE devices and gather informations or control them.

Stay tuned for more Tactigon’s code!


