## Architecture Overview

This chapter is to get a brief overview over the whole architecture and the interface between the applications.

![Architecture Overview](https://github.com/digitalhhz/digital_hhz/blob/master/Documentation/Pictures/Infrastructure%20Digital%20HHZ/Architecture%20Overview.png)

## Sensors

### Overview

The Digital HHZ environment provides the following sensors:

* **DHT11 – Temperature and humidity**  
The DHT11 is a combined sensor which provides temperature and humidity data. The temperature is measured in Celsius (C). The humidity is measured in Percent (%). 

* **BH1750 – Light**  
The BH1750 is a sensor which provides information about the light conditions. The data is measured in Lux (lx).

* **HC-SR501 – Motion**  
The HC-SR501 is a sensor which provides information about the movements in close proximity. The sensor returns a Boolean value: True if there has been a movement, false if there has not been a movement.

* **REHAU Air Quality – Air Quality**  
The REHAU Air Quality sensor provides information about the indoor air quality. It measures the amount of volatile organic compounds (VOC) and represents it using an own metric.

### Setup

**DHT11 – Temperature and humidity**  
The DHT11 is wired to an Arduino Nano v3 board. The board is also wired to an NRF24L01 radio transceiver module. The Arduino board serves as a computing module to gather sensor data and to send it to a single point of contact (ESP8266 module) for subsequent data processing. Therefore, it uses the MySensors library which provides basic functionality for the aforementioned aspects and an integration for Home Assistant. For further information, see: https://www.mysensors.org/build/humidity and our corresponding GitHub page: https://github.com/digitalhhz/digital_hhz/tree/master/Sensors/DHT11_Humidity_Temperature.

**BH1750 – Light**  
The BH1750 is wired to an Arduino Nano v3 board. The board is also wired to an NRF24L01 radio transceiver module. The Arduino board serves as a computing module to gather sensor data and to send it to a single point of contact (ESP8266 module) for subsequent data processing. Therefore, it uses the MySensors library which provides basic functionality for the aforementioned aspects and an integration for Home Assistant. For further information, see: https://www.mysensors.org/build/light-bh1750 and our corresponding GitHub page: https://github.com/digitalhhz/digital_hhz/tree/master/Sensors/BH1750_Light.

**HC-SR501 – Motion**  
The HC-SR501 is wired to an Arduino Nano v3 board. The board is also wired to an NRF24L01 radio transceiver module. The Arduino board serves as a computing module to gather sensor data and to send it to a single point of contact (ESP8266 module) for subsequent data processing. Therefore, it uses the MySensors library which provides basic functionality for the aforementioned aspects and an integration for Home Assistant. For further information, see: https://www.mysensors.org/build/motion and our corresponding GitHub page: https://github.com/digitalhhz/digital_hhz/tree/master/Sensors/HC-SR501_Motion.

**REHAU Air Quality – Air Quality**  
The REHAU Air Quality sensor is delivered in a form factor of a USB stick. To read sensor data, the USB stick has to be plugged into a computing unit which supports USB and its communication protocols. Therefore, we are using a Raspberry Pi 3. The Raspberry Pi deploys two scripts: one for reading data and one for sending it to the MQTT broker via Wi-Fi. For further information, see: https://github.com/patchwork-toolkit/agent-examples/tree/master/airsensor and our corresponding GitHub page: https://github.com/digitalhhz/digital_hhz/tree/master/Sensors/REHAU_Air_Quality.

**ESP8266 – Compute unit with integrated radio module**  
The ESP8266 is a compute unit with an integrated radio module. The ESP8266’s purpose is to gather data from the temperature, humidity, light and motion sensor and to send it to the MQTT broker via Wi-Fi. In our project, it follows a catch-and-dispatch principle and serves as a single point of contact for the aforementioned sensor nodes. Doing so, only the ESP8266 module needs to be registered as a network device. This facilitates device management as well as network consumption. Alternatively, each sensor node could be equipped with an ESP8266 module for sending data directly to the MQTT broker. But this approach would increase the complexity in device management and network consumption. For further information, see our corresponding GitHub page: https://github.com/digitalhhz/digital_hhz/tree/master/Sensors/ESP8266_GatewayWifiMQTT.

### Sensor Architecture

![Architecture](https://github.com/digitalhhz/digital_hhz/blob/master/Documentation/Pictures/Infrastructure%20Digital%20HHZ/Architecture.png)

### Sensor Case

![Sensor Case1](https://github.com/digitalhhz/digital_hhz/blob/master/Documentation/Pictures/Infrastructure%20Digital%20HHZ/SensorCase1.png)

![Sensor Case2](https://github.com/digitalhhz/digital_hhz/blob/master/Documentation/Pictures/Infrastructure%20Digital%20HHZ/SensorCase2.png)


## Server

Our “Digital HHZ” environment is hosted on a single server, based on Ubuntu. We don’t use a cluster for hosting the applications, to have the maintenance as simple as possible.
The whole Architecture is supported by a Docker Cluster to implement other projects in this environment.


**Hardware Specifications**  
The used server has the following specifications:
* Intel Core i5
* 8 GB Ram
* 160 GB HDD

### Central Server

On the central server is running the main application to provide Home Assistant as messaging Hub on which all the other applications can communicate. The os of the server is Ubuntu 16.04 LTS.

The following software is used to support our project Goal on the central server.

**Home Assistant**  
An open-source home automation platform to track and control all devices at home and automate control.

**Mosquitto**  
Mosquitto is an open source message broker that implements the MQTT protocol.

### Management Server

The management server provides useful application to support the administration of the whole environment. Therefore, are tools installed, to connect on the central server, to debug the MQTT messaging flow and to monitoring the sensor connection.

The management server also provides an external remote connection via TeamViewer. 

### Docker Server

The Docker server can run Docker application which are built from other HHZ student. These Docker apps have access to the Home Assistant platform to communicate with all the other connected sensors, applications and devices. Therefore, it’s a good foundation to create new hackathon projects which are easily integrated in the environment to run longer than two days.
The advantage of using Docker apps is that these apps can be transferred to other environments and the apps can individually turn on or off.

The Docker server can be upgraded to a Docker cluster in which can be more powerful Docker apps be hosted. 


## Network

This chapter provides some brief information on our network environment for the Digital HHZ project. It is assumed that the reader is familiar with basic networking concepts.

### Considerations

The Digital HHZ project intends to provide a sensor infrastructure for every room that is included. Sensors should communicate with other entities such as Home Assistant or Docker Containers. Therefore, laying out a profound networking concept is crucial for future work with the Digital HHZ project.

In the following, we present our main considerations that are somewhat interrelated and interdependent:

* **Complexity should be as low as possible**  
In general, the complexity in terms of networking has to be as low as possible. This refers to e.g. the overall setup of the network environment or the effects of changes on the network environment.

* **Maintenance should be easy**  
The Digital HHZ environment implements a sensor infrastructure for each room that is included. In future, the number of sensors or the type of sensors might change. Therefore, the network environment has to support a change of sensors.  
Also, when working with the Digital HHZ infrastructure, respectively sensors, servers, network devices etc., the network environment has to allow for easy maintenance from a system administrator’s perspective.

* **Adding new rooms should be easy**
Currently, the Digital HHZ project covers three rooms. In future, we might decide to include more rooms to the project. Hence, the network environment has to allow for an easy way of adding and removing rooms.

### Implementation and Setup

Before moving to the actual implementation and setup part, the circumstances at HHZ shall be denoted:

* Each room is equipped with several RJ45-ports (Ethernet ports)
* All RJ45-ports join up to a patch panel in a central server room

Based on our prior considerations, we have designed the network environment in the following way:

* For each room that is included in the Digital HHZ project, we have chosen one RJ45-port that is designated only to the Digital HHZ project. This port connects to a router which serves as an access point (no DHCP or other services).
* In the central server room, the designated RJ45-ports are connected to a switch which is designated to the Digital HHZ project. Hence, all rooms are connected via our central switch.
* In the central server room, a router is connected to our switch. Its purpose is to serve as a central router which provides DHCP services to all devices that are connected to the local routers in the class rooms.
* In the central server room, the following physical servers are connected to our central switch: Central-Server, Mgmt-Server and Docker1-Server (see server chapter).
* For each room that is included in the Digital HHZ project, a gateway node (see sensor chapter) is connected to the access point, respectively the local router.
* The central router uses static IP addresses for physical servers such as Central-Server, Mgmt-Server and Docker1-Server as well as local routers. All other devices, e.g. Raspberry Pis or gateway nodes receive a dynamic IP address. 

This setup has the following benefits:
* All rooms are connected with each other. If you are connected to a local network, respectively a local router in a class room, you can access all network devices such as routers as well as servers.
* The sensors connect to the gateway nodes. They are decoupled from the network environment. Hence, removing or adding sensors will not affect any network configurations.
* From a networking perspective, adding new rooms only requires to patch an RJ45-port to our central switch and to setup up a local router in the corresponding room.