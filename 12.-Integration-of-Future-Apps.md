# Integration of future apps

## Blackbox approach

The default communication interface is implemented via MQTT so that a simple way for message-based data exchange is provided. In order to enable the third-party app to communicate with the Digital HHZ (DHHZ) environment, an MQTT client must be implemented on the app-side. Depending whether the webapp only fetches data from the DHHZ MQTT broker or it also transmits data to the MQTT broker, subscribe and/or publish functions must be implemented.

The DHHZ environment can, in most cases, be regarded as a black box with the MQTT interface being the only touch point. Without going into too much detail, there are possibilities to register new components into the home-assistant platform of DHHZ, but in most cases message exchange via MQTT is sufficient.

## Data exchange scenarios

### Scenario 1: Transmit & fetch data
![Scenario 1](https://github.com/digitalhhz/digital_hhz/blob/master/Documentation/Pictures/Infrastructure%20Digital%20HHZ/TransmitAndFetch.png)
The third-party webbapp fetches data from the DHHZ environment (e.g. sensor data) and also transmits data (e.g. computation results or additional sensor data).

**Examples:** Interconnected hub systems (e.g. HomeKit/Homebridge, Domoticz etc.)

### Scenario 2: Fetch data only
![Scenario 2](https://github.com/digitalhhz/digital_hhz/blob/master/Documentation/Pictures/Infrastructure%20Digital%20HHZ/FetchDataOnly.png)
The third-party webbapp only fetches data from the DHHZ environment (e.g. sensor data) to either compute it internally or simply visualize it. 

**Examples:** Dashboards and data analyzing tools.

### Scenario 3: Transmit data only
![Scenario 3](https://github.com/digitalhhz/digital_hhz/blob/master/Documentation/Pictures/Infrastructure%20Digital%20HHZ/TransmitDataOnly.png)
The third-party webapp only transmits data into the DHHZ environment (e.g. sensor data) for the sake of data integration.

**Examples:** Sensor gateways (e.g. mysensors, enocean)

## MQTT.js - Installation and interface implementation
The following documentation contains examples for Javascript (NodeJS) based web apps and is applicable for all presented scenarios. Our MQTT module of choice is MQTT.js as it provides a simple node and Javascript MQTT client and parser. The documentation is kept short and it only contains the crucial steps. For in-depth information and additional options we refer to the official [MQTT.js github](https://github.com/mqttjs/MQTT.js).

### Installation via npm

`npm install mqtt --save`

Using the `--save` parameter, the required dependencies are added to the package.json file.

### Implementation of the MQTT interface

**Load** module and **create** MQTT client:

```javascript
mqttServer = 'mqtt://mqtt_ip';
mqttUsername = 'digitalhhz';
mqttPassword = '';

var mqtt = require('mqtt')
var client  = mqtt.connect(mqttServer,{username: mqttUsername, password: mqttPassword})
```

**Subscribe** topic:

```javascript
client.on('connect', function () {
  client.subscribe('topic')
})
```

**Publish** to topic:

```javascript
client.on('connect', function () {
    client.publish('topic', 'Hello world')
})
```

**Handle** message:

```javascript
client.on('message', function (topic, message) {
  // do fancy message stuff
  client.end()
})
```

It is recommended to use handler functions to filter, parse or validate messages as well as open and close MQTT connections (or rather release them back into the connection pool) via `client.end()`.