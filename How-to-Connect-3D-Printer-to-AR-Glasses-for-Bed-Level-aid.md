https://youtu.be/Vgg4weHSiTQ 

Hello! This is our latest project: an augmented reality application that connects to an OctoPrint instance and allows you to control your 3D printer – hands free!!! Connect 3D Printer to AR Glasses!!!

Think about every time you had to level your heatbed, maybe with auto-level plugin, and switch from thumbscrews to the mouse, forth and back until the bed is OK.

Not to mention the need of the PC, or the browser on your mobile device, not always friendly on these devices.

Here comes The Tactigon Skin (T-Skin), an awesome device, programmable with Arduino IDE that integrates 9DoF IMU with accelerometer, gyroscope, magnetometer, four programmable buttons, and an ergonomic case which lets you use your hand while wearing it!

# Things Used in This Project

## Hardware

* Tactigon Skin
* Android Device
* Raspberry
* 3d generic printer

## Software

* Processing
* Arduino IDE
* Google Cardboard VR SDJ
* Octoprint

## Prerequisites

In order to progress with this project, you need some software and hardware available:

* your own installation of Processing 3.4, with Android Mode enabled (including VR Mode).
* A running – reachable instance of OctoPrint: we used a Raspberry Pi to host it, thanks to OctoPi image. You can use any OctoPrint installation.
* A Smartphone capable of running Google Cardboard software, and with Bluetooth Low Energy compatibility.
* An Augmented Reality Headset with space for a smartphone, we choose the first headset we found on the web.
* The Tactigon Skin (T-Skin) as controller.
* Arduino IDE to program The Tactigon Skin.

## Processing Installation

Processing is available for free download at [https://processing.org/.](https://processing.org/)Installation is straightforward. Once setup has finished, we can move on and install the Android Mode.

To install Android Mode, we click on the Java button in the upper-right corner and select Add Mode.. Select now Android Mode and start the download with the Install button.

## OctoPrint

[OctoPrint ](https://octoprint.org/)is an awesome platform to control a 3D printer. Beside its awesome web server designed to interact with almost any 3D printer, it exposes API which allows developers to implement their own interface, application or even gadget to place in the kitchen and keep an eye on the printer status, handle its files and print jobs. Installing this on the Raspberry Pi, allows to integrate all the electronic in the 3D printer case!

All you need is to setup its web server and get the API KEY to send commands via POST requests.

## Google Cardboard

Processing offers a simplified way to program for Cardboard. Although we use an Augmented Reality device, using this Virtual Reality environment allowed us to avoid any trouble on splitting the screen for each eye. We finally flipped the image on the screen to have a nice view on the Augmented Reality goggles. To use Google Cardboard application, a device with Accelerometer and Gyroscope is needed. We also use Bluetooth Low Energy to connect to the T-Skin device.

## Augmented Reality Headset

We got this Augmented Reality headset. It provides a place to put the smartphone in, and the frontal translucid screen reflect the smartphone screen to have a nice view of both reality and data showed by the smartphone.

![immagine](https://github.com/user-attachments/assets/b66699cc-23ec-4527-bbb7-0bb8611feb45)

## The Tactigon Skin (T-Skin)

[The Tactigon Skin](https://thetactigon.org/products/#tactigon-skin) is a programmable device (with Arduino IDE) that offers a nice microcontroller unit (STM32, 32MHz, 32 Bit) coupled with a 9DoF IMU with Accelerometer, Gyroscope and Magnetometer. Bluetooth Low Energy radio is integrated in the device, as an RGB LED and ambient temperature and pressure sensors. Its ergonomic case provides four programmable buttons.

The Tactigon Skin (T-Skin)

The gesture controller made easy!

## Arduino IDE

The Tactigon Skin is programmable with Arduino IDE, by downloading and installing the board and the library developed by Next Industries. We need it to program our T-Skin with the right sketch (more than 50 applications available on the website) to interact with the Processing application running on the Android Smartphone.

## Architecture

In this project, we connected The Tactigon Skin and the Android smartphone via Bluetooth Low Energy. The T-Skin sends gesture data to the Android Application, which in turn select the right menu on the screen. T-Skin’s Buttons are used to click the selected on-screen button. The Android Application interacts over WiFi with Raspberry Pi and OctoPrint server, sending HTTP Get and HTTP Post requests to fetch data or send commands. OctoPrint’s API KEY are embedded in the requests. OctoPrint talks to the printer over USB cable.

## Connect 3D Printer to AR Glasses

OctoPrint is a fantastic environment which exposes REST API, with JSON reply. It enables remote control of your 3D printer(s) over HTTP connection.

BUT you need traditional control input devices!

![immagine](https://github.com/user-attachments/assets/2ba9725b-85cb-4396-9c81-908f5bb5fd1a)

First version, with no input, only data visualization
By using this application, you will have temperatures, progress percentage, estimated times, stop button, and many more features offered by OctoPrint directly in your AR device!

Tactigon Skin acts as human interface to provide a cozy process.

This application uses Cardboard SDK, but thanks to Processing for Android VR mode, we made it easy to customize for everyone who would like to expand its functionality, edit the user interface, or input behaviour.

First integrations with T-Skin, browse temperature, progress, ETA… And yes, always Michele printing Cessna’s wings…

## Final Results

Whis How to Connect 3D Printer to AR Glasses article is ended, and now you can seethe final result on our YouTube Channel. With gestures, you can browse printer“Parameters”, like % Complete, Print Time and Print Left (see Figura 1) or in the “Status” menu you can see Bed Temperature,Tool Temperature and Printer Status (Printing, Operating, Error). A button is reserved for Home axis X and Y, while another button is dedicated to the Bed Level assistant. You press the “3” button and move your hand to move the bed (or the hotend) in different angles to check the level!
 
You can also “Start” o “Stop” printer, with the menu “Command”. Parameter can be shownor hidden by using the parameters buttons.
 
We showed how to Connect 3D Printer to AR Glasses for a fast and easy bed leveling, and much more!




