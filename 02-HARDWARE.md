## b.o.m.
for this project you need:
* an ESP3C6 with 8mb memory

Optional you can connect an LED and a tactile button. This is convenient when you put the device in a housing.<br><br>
![min_hardware](https://user-images.githubusercontent.com/12282915/230369969-7a711c03-ca7b-4baa-9a99-e3cf2f364e12.jpg)

 
## The ESP32C6 
This is the micro cpu that connects to the user via wifi. All zigbee commands come from the ESP32 and are broadcasted by the same radio.

On the ESP32C6 a software is running which needs to be flashed to it. Use an ESP that is cleaned from wifi credentials and filesystem. Or a new one.
The software is packed in a binary file (e.g. ESP32C6-Zigbee2Mqtt-0_2.bin). This file should be flashed on the ESP. How to do that is explained in a lot of articles on the web, there is also a manual in the readMe.txt. 
The software only needs to be flashed once. Future updates are very convenient via O.T.A. <br><br>
**Please note:** The binary is compiled with memory partition scheme: "8M with spiffs(3MB APP/1.5MB SPIFFS)"

## Flashing the ESP32
It seems that this is causing troubles sometimes, so here are some hints.
If you can work with arduino IDE, first flash another small programm so that the bootlader and partitiontable are in place.
Then use ESP-Launchpad (from the manufacturer espressif) to flash the .bin file at address 0x10000.
Another smart way If you can work with arduino IDE: First flash an ota update software (from the examples "OtaWebUpdater") and use this to flash the .bin file.


## power supply
You can use a wall plug power supply like in the picture. I use a power supply of 3A.