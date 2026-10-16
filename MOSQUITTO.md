The devices can send messages about their state or readings. Examples:
- A temperature sensor:  {"idx":6512,"temp":23.8,"hum":55.0}
- a motion sensor: {"idx":7212,"motion":1} (motion seen)
- a smart socket: {"idx":7272,"state":1}  ( the socket is on )
- a smart bulb: {"idx":7264,"state":1}  ( the lamp is on )

On the other hand we can send mosquitto messages to the intopic to control a device. 
we assume that the intopic in mqtt settings is defined as "esp32c6/in. We always need to know the idx of the device.<br>
The message should go to /esp32c6/in/idx, e.g. esp32c6/in/1234 
Examples:
- put a smart socket or bulb on: {"state":"ON"}
- put a smart bulb in a certain color/level: 
{
  "state": "ON",
  "level": 80,
  "color": {
    "r": 255,
    "g": 128,
    "b": 0
  }
}
The software filters out the idx and looks-up the devicenr and the devicetype.

This allows us to make our device voicecontrolled, with the help of p.e. Homey 