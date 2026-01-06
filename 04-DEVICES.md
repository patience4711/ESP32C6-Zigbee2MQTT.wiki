## registering
In the menu item "devices" you can add or remove devices to your system. Open the page "devices", click add and fill up the relevant data. The Dom idx is an identifier that you need when you use the program "domoticz". 
Now click save, the will be saved. 

## joining
Remember that joining only works when the device is brought in joining modus. This is usually done by resetting the device. Example to put a bulb in joing mode: power-on / power off 10 times (not too fast). The bulb starts to flash.
The device must be binded (joined) to the Zigbee network. When you go back to the menu 'devices' you can see which devices are registered. When joined,  there is an id in the addressfield, e.g. 12AB. 

To the left you'l see a button 'join'. If you click this, the joining process starts.<br> Now put the device in joining mode. When the system catches a message from the device, this is a 45CA announcement. From this message the short-address and ieee-addres is extracted and added to the device data. Now the joining is done and we can receive messages from the device an can send messages to it.
Tip: You can open a second instance of the webinterface and go to the console. The joining process is displayed there. Type 10;diag to see all info.

