# Overview

As we saw in the previous article ([Tutorial – How to control motor with The Tactigon – Part I – Hardware](https://www.thetactigon.com/how-to-control-motors-with-the-tactigon-one/)), The Tactigon can be connected to a serial motor control board. In this article we’ll look at how to handle it via software (a simple sketch to control motor). The Tactigon will receive commands sent by the controller connected in BLE, and will communicate to the motor control board motor speeds. This part will show the sketch to control motor with The Tactigon ONE.

# Sketch

The sketch running on The Tactigon exposes a BLE Characteristic in which the Controller can write in. You can use every BLE Central unit as controller as long as it sends customizable data. The motor board read a single Byte where:

![immagine](https://github.com/user-attachments/assets/585afd87-4023-44c1-9356-ef52ca8c1f7e)

## Serial Transmission

The Tactigon UART library exposes a function to send chars. We use this library to communicate with the motor control board.

![immagine](https://github.com/user-attachments/assets/c62151b3-477d-47f1-9a2a-c2fb8da62b6f)

We prepare a callback to be triggered when the BLE Characteristic receives something:  

![immagine](https://github.com/user-attachments/assets/e90a1d1f-01ed-4c75-9a1d-d8a01592b78c)

In the setup() we initialize LEDs and turn them off, initialize the BLE Peripheral Mode, create the BLE Characteristic and its UUID, and assign the callbacks created.  

![immagine](https://github.com/user-attachments/assets/0abbbde4-4362-4115-8204-969c65d4d086)

Since callbacks handle serial communication, loop() will only cycle LEDs.

![immagine](https://github.com/user-attachments/assets/98471faf-7de7-4ddc-94dc-234bcc240489)

# Conclusion

The Tactigon UART library gave us the ability to control a tracked rover, but everything with an UART interface can be connected to The Tactigon. 
**Remember to download the sketch to control motor!**




