# SC² - Smart Cup Coaster

> “There are three intolerable things in life—cold coffee, lukewarm champagne, and overexcited women…” -- Orson Welles

_This may help to fix the first o. ;) [SCNR]_

This project was an [entry](https://www.hackster.io/3magku/sc-smart-cup-coaster-f126f0) to the ["ESP8266 IoT Contest - Simplify the Connected World"](https://www.hackster.io/contests/ESP8266) on [project](https://www.hackster.io/3magku/sc-smart-cup-coaster-f126f0)

## The Forgotten Cup Of Coffee
You make yourself a nice hot cup of coffee, you take it with you to your desk, but since it is too hot to drink it immediately, you leave it there and continue with your work - next time you remember it, the coffee is already cold.

If you had a smart coaster to place your cup on, a coaster monitoring the temperature and notifying you before it gets too cold ...

## SC² - Smart Cup Coaster
The idea of a
* connected device to place a cup of coffee (or tea) on with
* contact-less temperature measurement and
* smart monitoring of cool down rate;
* Configurable via web interface and providing
* notification via email or text message before the beverage gets to cold;
* Based on an ESP8226 board (i.e. SparkFun ESP8266 Thing - Dev Board);
* Featuring the [myDevices  Cayenne](https://mydevices.com/) IoT platform.

## The Prototype
The prototype is based on
* a Lolin V.3 NodeMCU ESP8266 microcontroller (ESP-12E),
* a TMP006 Contact-less Infrared Thermopile Sensor (datasheet) Breakout
* and a RGB (tri-color) LED - Common Anode

built into 
* an empty 10-disc cake box.
* The NodeMCU is placed and connected into a half-cut breadboard (400 pin);
* the TMP006 breakout is connected via four male-to-female jumper wires: GND to GND, SCL to D1, SDA to D2 and VIN to 3.3V;
* the RGB LED is placed and connected into the breadboard, the anode pins are connected through three 100 Ohm resistors to NodeMCU pins D5 - D7, common cathode is connected directly to a GND pin;
* the half-cut breadboard with the NodeMCU and the RGB is placed and fixed (hot glue) on the base inside the cake box;
* the TMP006 is placed and fixed (hot glue) on the center spindle;
* a hole is cut into the center of the cake box cover for the TMP006 sensor;
* another hole is cut into the side of the cake box for a power/USB cable;

![SCC Prototype](https://hackster.imgix.net/uploads/attachments/339945/collage_ohne_titel_(1)_XAeUKiz6YY.jpg?auto=compress%2Cformat&w=680&h=510&fit=max)

A more detailed BOM: [here](https://www.hackster.io/3magku/sc-smart-cup-coaster-f126f0#things)

### Features
* Contact-less temperature reading from cup / glass placed on coaster using an infrared temperature sensor inside the coaster; no sensors to be fixed on vessel or to be put into liquid;
* Direct visualization of temperature via RGB LED (i.e. red = hot, green = ready, blue = cold);
* Embedded HTTP server exposing sensor reading as JSON data;
* myDevices - Cayenne integration enabling online monitoring, configuration and notification;

### Function
* After power-on the device tries to connect to a configured WiFi network and to the myDevices Cayenne platform (using the configured credentials - see code).
* While initializing the LED is (low) red, after initialization and successful connection to the Cayenne platform, the LED lights up white for a second an then turns to green to signal status ready.
* When a cup with hot beverage (i.e. coffee, tea, hot chocolate etc.) is placed on the surface of the coaster the LED changes to red, if the cup's temperature is above a given threshold temperature or to blue, if its temperature is below.
* If the cup is removed from the coaster (i.e. for drinking), the LED changes back to green until it is placed back onto the coaster.
* While a warm/hot cup is "detected" (TMP006 object temperature reading is significant higher than the die temperature reading), difference temperature between the threshold temperature and the object temperature reading is calculated. If no cup is present, the difference temperature is always set to zero.
* Sensor readings (die temperature and object temperature) and the calculated difference temperature are published to a Cayenne dashboard (see here).
* The threshold temperature can be set with an actuator on the Cayenne dashboard and is stored persistently on the devices (using SPIFFS) .
* For notifications a trigger can be defined on the Cayenne dashboard monitoring the difference temperature and running if its value drops below zero (<0 !).
* Sensor readings (die temperature and object temperature) are also provided via a simple web service as JSON data - accessible via the URL http://scc.local/json when the device is connected to a WiFi network.

![SCC prototype](https://hackster.imgix.net/uploads/attachments/339902/sc2_-_prototype_3_7jXxrjiBUa.png?auto=compress%2Cformat&w=680&h=510&fit=max)

## More Information

For more information see the [project page](https://www.hackster.io/3magku/sc-smart-cup-coaster-f126f0) on hackster.io!