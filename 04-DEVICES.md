## registering
In the menu item "devices" you can add or remove devices to your system. Open the page "devices", click add and fill up the device name.  
Now click save, the device will be saved.

## join
In order to be able to talk with the coordinator, a device must be "joined" to the network. Normally this works like so:
The coordinator gets a special state "permit join" in which it listens to and accepts announcement messages from a device. Those messages are sent by the device when it is brought in joining mode. In this message there are address data included. These data are remembered by the system. Now the device has an identity in the network that is used to analize incoming messages to find out to which device they belong and what other data to extract.
 
## how to start joining
- in the menu 'devices' go to the device you want to join
- now click the join button left below
- put the device in joiningmode (please see below). 
- normally the device will be joined, when finished you are informed.
- The whole joining and discovery process is recorded in a logfile, you can view this (on-time) and copy if desired. 

It is important that you first start the joining on the ESP32-Zigbee2Mqtt before putting the device in joining mode. 
## joining mode on the device 
Put a bulb in joing mode: power-on / power off 6 (or more) times (not too fast). The bulb starts to flash.<br>
A temperature sensor or motion sensor: push the rest button until the led starts blinking.<br>
A smart socket, keep the on/off button pressed until the led starts to blink.<br>

When joined, the device gets an Ieee address and a short address. The short address is used to identify the device in the zigbee communication.  When you go back to the menu 'devices' you can see which devices are registered. When joined,  there is an id in the addressfield, e.g. 12AB. The IDX is generated but you can override this.

Tip: The joining process is logged into a file. You can read this by clicking the link in the join page, Or go to /ip_of_esp32/readDebug. Copy the text here and paste it in a textfile for analysis.

## joining problems.
Normally any device joines within a few seconds. Sometimes however a device seems to refuse joining, whatever you try to get it in joining modus. In the case of a cheap temperature sensor type ZTH01, it joins immediately following this procedure:
- 1: Hold the resetbutton on the sensor down for 15 seconds and the remove one battery.
- 2: Power cycle the system so that the coodinator is freshly restarted.
- 3: In the page 'devices' select your device and click join.
- 4: Hold down the resetbutton on the sensor and place the battery back.
- 5: Wait until the sensorled starts to blink before release the button. I will join within a second.