# Overview

In this guide we will learn how to install needed libraries and board files to use The Tactigon from Arduino IDE using a simple USB Cable

# Step I: Download Boards and Libraries for Arduino IDE
First of all, open your Arduino IDE and click File -> Preferences as shown in Figure 1.

![immagine](https://github.com/user-attachments/assets/486df41d-6352-4bb6-bba2-56f8bd3a524a)

In the “Additional Boards Manager URLs:” insert the following link http://www.nextind.eu/arduino/package_next_index.json 

as shown in Figure 2: 

![immagine](https://github.com/user-attachments/assets/697c9f47-2531-4569-b0be-137c05e7c3c0)

Now our IDE is able to find The Tactigon’s board and libraries. To download we will open the Arduino Boards Manager by clicking Tools -> Board: -> Boards Manager… as shown in Figure 3.

![immagine](https://github.com/user-attachments/assets/756048fd-7655-42d4-b684-234fcb455dfe)

Once the Board Manager has loaded all available boards, write Tactigon in search field as shown in Figure 4.

![immagine](https://github.com/user-attachments/assets/df0b0586-3592-4ea1-8f7f-2c68b323398d)

To proceed with the download, click on the Install button in the Tactigon’s row.

![immagine](https://github.com/user-attachments/assets/bf1842e8-d089-4085-93c3-c6ddc2e00d7a)

The process will take few minutes depending on internet connection. Total size is approximately 120Mb.

![immagine](https://github.com/user-attachments/assets/b82b0da8-e907-4c46-838f-afb0afbec643)

Once download is done, the “installed” tag will appear next to Tactigon by Next board as shown in Figure 7.

![immagine](https://github.com/user-attachments/assets/52f86971-fe16-49c6-a190-e936b3e7b2a2)

As a result, to double-check board installation click on Tools -> Boards -> and NextBoard should appear under STM32 Boards as shown in Figure 8.

![immagine](https://github.com/user-attachments/assets/97e1ee35-c939-4811-a0e3-3196a524b2d8)

# Step II: Install Virtual Com Drivers

To start download the drivers from this link: http://www.nextind.eu/arduino/en.stsw-stm32102.zip

Extract all files in a folder as shown in Figure 9. Now open VCP_V1.4.0_Setup.exe file and click Next as shown in Figure 10 and take note of the Installation Path as shown in Figure 11. Click Install to proceed.

![immagine](https://github.com/user-attachments/assets/00d85551-77ca-4771-a84d-bcd85f169256)

![immagine](https://github.com/user-attachments/assets/368c8a2b-ba33-4b03-aef0-792fc943cb9b)

![immagine](https://github.com/user-attachments/assets/0d504dff-5ab8-4942-a721-34859296d57a)

![immagine](https://github.com/user-attachments/assets/d4c757f4-8db0-41c0-8060-368a699d9f5a)

Now we need to check our system architecture (x86 or x86_64).

On Windows 10, right click on Start Menu and select “System” as shown in Figure 13.

![immagine](https://github.com/user-attachments/assets/41c7c54c-448b-48ed-90ca-f6f1886bf69c)

In this screen you need to check if it reports 32bit Operative System or 64bit Operative System.

![immagine](https://github.com/user-attachments/assets/4484a9b5-8bff-4183-a423-9dd6edb3edad)

Now open the path we annotated in Figure 11 and run:

32bit OS: dpinst_x86.exe

64bit OS: dpinst_amd64

![immagine](https://github.com/user-attachments/assets/0e7b1462-2599-4380-bdae-9756c33cae8f)

When the installation wizard has completed install, connect The Tactigon to the PC with micro USB cable, open Device Manager and check if Under COM and LPT Ports the device STMicroelectonics Virtual COM Port is present. Take note of the COMxx number showed as we need this later.

![immagine](https://github.com/user-attachments/assets/0cbc46c4-c67a-4fb9-8407-39fcb59ecc46)

# Step III: Setting Up COM in Arduino IDE

Now we’re almost ready to go: Drivers and Libraries are installed, we need to choose the right Upload Method and Port in Arduino IDE.

Furthermore, click on Tools -> Port and select the same port we took note on Figure 16.

![immagine](https://github.com/user-attachments/assets/164e7434-fe51-4588-af6f-118661599ff8)

Finally, click again on Tools -> Upload Method and select USBSerial as shown in Figure 17.

![immagine](https://github.com/user-attachments/assets/6dae2f6c-4680-42a7-ab23-4765ba344bae)

# Well Done! The Tactigon Quick Start has ended!

You can now upload sketches on The Tactigon!

Follow this link to enter Tactigon’s Library documentation. [Libraries Documentation](https://thetactigon.com/arduino/doxygen/index.html)