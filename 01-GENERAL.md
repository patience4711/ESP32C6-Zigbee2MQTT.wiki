## working
This ESP32C6 device has 1 radio, shared by wifi and zigbee. This means it can communicate with zigbee devices and can broadcast a webinterface.

The ESP32C6_Zigbee2Mqtt is capable of communicating wireless (via Zigbee) with your zigbee devices. Via this Zigbee channel it can collect values and send commands. These values are broadcasted via Mosquitto which is a wifi application. Therefore the device should be connected to your home network (wifi).
## Zigbee
The Zigbee network has several components, one is the 'coordinator' which is running on the zigbee module. The coordinator formes the zigbee network and can allowe a device to join. 

At boot this coordinator is initialized and should be running.

## reception
The devices can send data (f.i. a temperature sensor sends tempreature readings). The data is decrypted and recalculated by the system and send via mosquitto.
## LED signals 
You can connect an external led to the ESP, this has the same behaviour as the blue on-board LED.
When the onboard LED:<br>
- is continuously on color blue: An accespoint has been opened.<br>
- flashes 3 times at boot: Wifi connected.<br>
- flashes serveral times: reception of zigbee messages (can be disabled via webui)<br>
- goes on when pushing the button: reboot when button released.<br>
- goes on and off when pusshing the button: Drop wifi and start AP<br> 
- When the network is open for joining, the led is green
 ## external button / led
You can connect an external tactile switch to the ESP, this has the same behaviour as the on-board flash button.<br>
An eventual external led does the same as the blue onboard led.

### functions of the button / led
The led flashes 3 times at boot, meaning that a connection to wifi is made. When it lights up continuously, the accesspoint is opened.
<br> When the coordinator is started, the led flashes at every send command, and at a poll once.<br>
- Reboot: Keep the button pressed, the LED goes on after a few moments.
If you release it now, the ESP-ECU will reboot.<br>

- Reset WIFI: Keep the button pressed. The LED goes on and after a few seconds off again. If you release the button now, the ESP will drop the wifi credentials and reboots into the accesspoint.<br>


