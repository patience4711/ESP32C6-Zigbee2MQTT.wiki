## registering
In the menu item "devices" you can add or remove devices to your system. Open the page "devices", click add and fill up the relevant data. The Dom idx is an identifier that you need when you use the program "domoticz". 
Now click save, the will be saved. 

## how to start joining
It is important that you first start the joining on the ESP32-Zigbee2Mqtt before putting the device in joining mode. 
This is usually done by resetting the device. Example to put a bulb in joing mode: power-on / power off 10 times (not too fast). The bulb starts to flash.
The device must be joined to the Zigbee network before the zigbee communication works. When you go back to the menu 'devices' you can see which devices are registered. When joined,  there is an id in the addressfield, e.g. 12AB. 

To the left you'l see a button 'join'. If you click this, the joining process starts.<br> Now put the device in joining mode. When the system catches a message from the device, this is a 45CA announcement. From this message the short-address and ieee-addres is extracted and added to the device data. Now the joining is done and we can receive messages from the device an can send messages to it.
Tip: The joining process is logged to a file. You can read this by clicking the link in the join page, Or go to /ip_of_esp32/readDebug. Copy the text here and paste it in a textfile for ananysis.

## joining problems.
Sometimes a device seems to refuse joining, whatever you try to get it in joining modus. In the case of a cheap temperature sensor type ZTH01 it joins immediately following this procedure:
- 1: Hold the resetbutton on the sensor down for 15 seconds and the remove one battery.
- 2: Power cycle the system so that the coodinator is freshly restarted.
- 3: In devices select your device and click join.
- 4: Hold down the restbutton on the sensor and place the battery back.
- 5: Wait until the sensorled starts to blink before release the button. I will join within a second.