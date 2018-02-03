# Integration of future apps

## Blackbox approach

The default communication interface is implemented via MQTT so that a simple way for message-based data exchange is provided. In order to enable the third-party app to communicate with the Digital HHZ (DHHZ) environment, an MQTT client must be implemented on the app-side. Depending whether the webapp only fetches data from the DHHZ MQTT broker or it also transmits data to the MQTT broker, subscribe and/or publish functions must be implemented.

The DHHZ environment can, in most cases, be regarded as a black box with the MQTT interface being the only touch point. Without going into too much detail, there are possibilities to register new components into the home-assistant platform of DHHZ, but in most cases message exchange via MQTT is sufficient.

## Data exchange scenarios

### Scenario 1: Transmit & fetch data
![Scenario 1](https://github.com/digitalhhz/digital_hhz/blob/master/Documentation/Pictures/Infrastructure%20Digital%20HHZ/TransmitAndFetch.png)
The third-party webbapp fetches data from the DHHZ environment (e.g. sensor data) and also transmits data (e.g. computation results or additional sensor data).

Examples: Interconnected hub systems (e.g. HomeKit/Homebridge, Domoticz etc.)

### Scenario 2: Fetch data only
![Scenario 2](https://github.com/digitalhhz/digital_hhz/blob/master/Documentation/Pictures/Infrastructure%20Digital%20HHZ/FetchDataOnly.png)
The third-party webbapp only fetches data from the DHHZ environment (e.g. sensor data) to either compute it internally or simply visualize it. 

Examples: Dashboards and data analyzing tools.

### Scenario 3: Transmit data only
![Scenario 3](https://github.com/digitalhhz/digital_hhz/blob/master/Documentation/Pictures/Infrastructure%20Digital%20HHZ/TransmitDataOnly.png)
The third-party webapp only transmits data into the DHHZ environment (e.g. sensor data) for the sake of data integration.

Examples: Sensor gateways (e.g. mysensors, enocean)

## MQTT.js - Installation and interface implementation
The following documentation contains examples for Javascript (NodeJS) based web apps and is applicable for all presented scenarios. Our MQTT module of choice is MQTT.js as it provides a simple node and Javascript MQTT client and parser. The documentation is kept short and it only contains the crucial steps. For in-depth information and additional options we refer to the official [MQTT.js github](https://github.com/mqttjs/MQTT.js).

