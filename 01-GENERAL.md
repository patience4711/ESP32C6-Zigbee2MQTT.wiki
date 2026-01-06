## working
This ESP32-Zigbee device consists of an ESP32 module and a zigbee module (see hardware). The modules are via a serial port connected. The device has 2 radio's, one for wifi (the Esp) and one for zigbee (the cc25xx). 

The ESP32_Zigbee2Mqtt is capable of communicating wireless (via Zigbee) with your zigbee devices. Via this Zigbee channel it can collect values and send commands. These values are broadcasted via Mosquitto. Therefore the device should be connected to your home network (wifi).
## Zigbee
The Zigbee network has several components, one is the 'coordinator' which is running on the zigbee module. The coordinator communicates 
* via serial (wired) with the ESP 
* and wireless with the inverters.<br> 

At boot this coordinator is initialized with a series of zigbee commands, and should be running.

## reception
The devices can send data (f.i. a temperature sensor sends tempreature readings). The data is decrypted and recalculated by the system and send via mosquitto.
## LED signals 
You can connect an external led to the ESP, this has the same behaviour as the blue on-board LED.
When the LED:<br>
- is continuously on: An accespoint has been opened.<br>
- flashes 3 times at boot: Wifi connected.<br>
- flashes serveral times: reception of zigbe messages<br>
- goes on when pushing the button: reboot when button released.<br>
- goes on and off when pusshing the button: Drop wifi and start AP<br> 

 ## external button / led
You can connect an external tactile switch to the ESP, this has the same behaviour as the on-board flash button.<br>
An eventual external led does the same as the blue onboard led.

### functions of the button / led
The led flashes 3 times at boot, meaning that a connection to wifi is made. When it lights up continuously, the accesspoint is opened.
<br> When the coordinator is started, the led flashes at every send command, and at a poll once.<br>
- Reboot: Keep the button pressed, the LED goes on after a few moments.
If you release it now, the ESP-ECU will reboot.<br>

- Reset WIFI: Keep the button pressed. The LED goes on and after a few seconds off again. If you release the button now, the ESP-ECU will drop the wifi credentials and reboots into the accesspoint.<br>


