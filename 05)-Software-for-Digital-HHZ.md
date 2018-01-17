## Home Assistant

Home Assistant is an open-source home automation platform to monitor, automate, and control various devices without the Cloud. The backend is developed in Python and is communicating over Websocket with the frontend which is built on Polymer.

In our project “Digital HHZ” we use Home Assistant to track and control various devices and sensors in many class rooms in HHZ.

The first step is to install Home Assistant on our Raspberry Pis.

### Home Assistant installation:

This installation of Home Assistant requires the Raspberry Pi to run Raspbian Lite.
Connect to the Raspberry Pi over SSH. Default password is raspberry.

You will need to enable SSH access:

```
$ ssh pi@ipadress
```

Update the system:

```
$ sudo apt-get update
$ sudo apt-get upgrade –y
```

Install the dependencies:

```
$ sudo apt-get install python3 python3-venv python3-pip
```

Add an account for Home Assistant called _homeassistant_:

```
$ sudo useradd -rm homeassistant
```

Next we will create a directory for the installation of Home Assistant and change the owner to the homeassistant account:

```
$ cd /srv 
$ sudo mkdir homeassistant
$ sudo chown homeassistant:homeassistant homeassistant
```

Next up is to create and change to a virtual environment for Home Assistant:

```
$ sudo su -s /bin/bash homeassistant 
$ cd /srv/homeassistant 
$ python3 -m venv .
$ source bin/activate
```

Once you have activated the virtual environment you will notice the prompt change and then you can install Home Assistant:

```
(homeassistant) homeassistant@raspberrypi:/srv/homeassistant $ pip3 install homeassistant
```

Start Home Assistant for the first time:

```
(homeassistant) $ hass
```

Once our system is installed, we can start creating groups and configure the rights for each of them. When launched for the first time, Home Assistant will write a default configuration file, called _configuration.yaml_, enabling the web interface and device discovery. It can take up to a minute for your devices to be discovered and appear in the user interface. The _configuration.yaml_ is written in YAML, stored in _.homeassistant_, and can be modified with a text editor.


## Docker

Docker is the world’s leading software container platform. We use Docker to eliminate “works on my machine” problems when collaborating on code with co-workers.

Containers are a way to package software in a format that can run isolated on a shared operating system. Unlike VMs, containers do not bundle a full operating system - only libraries and settings required to make the software work are needed. This makes for efficient, lightweight, self-contained systems and guarantees that software will always run the same, regardless of where it’s deployed.


## Software for Management and Maintenance

### MobaXterm

This terminal for Windows integrates both an X11 server (for screen export) and a PuTTY-based SSH client with tabs (to manage multiple simultaneous connections) and network tools such as VNC, RDP, Telnet , rlogin as well as Unix / Linux tools such as rsync, wget, sed, awk, grep ... etc. (thanks to Cygwin of course).

We can store up to 12 SSH sessions. Beyond that, we'll have to pay.

Link to download Mobaxterm:
http://mobaxterm.mobatek.net/download.html


### Gping

Gping is like regular ping, but with a graph. Ping is a small tool that lets you test whether the computer you’re using is able to communicate with the internet or a networked device. The command sends a small packet of data to a specified IP/URL and, if it receives a data packet back, you know you’re connected.

Ping also allows you to test the speed of your connection to that specified server, letting you know how long each packet takes to send and return. The longer the ping, the slower the connection.

Link to download Gping:
http://www.gping.com/


### Teamviewer

TeamViewer may be installed with an installation procedure, although the 'Quick Support' version will run without installation. To connect to another computer, TeamViewer has to be running on both machines. To install TeamViewer, administrator access is required, but once installed it can be run by any user. When TeamViewer is started on a computer, it generates a partner ID and password (user-defined passwords are also supported). To establish a connection between a local client and a remote client, TeamViewer generated ID and password of either client are required. The local client requires the remote client's ID and password to gain control over the remote client, whereas the remote client requires the local client's ID and password to gain control over the local client.

The general procedure for connecting remotely is that a person, A, would contact a second person, B, to connect to his system to aid him in some task. Both persons would have a copy of TeamViewer and launch it. Person A would communicate to person B his id and password provided by the application itself. Person B would use these details to remotely access the system of B. TeamViewer can be either installed permanently on a system or simply run without leaving any files on the system.

In our case a copy of TeamViewer is already installed in the server, to facilitate the maintenance and the management of the different functionalities of the system.

Link to download TeamViewer:
https://www.teamviewer.com/de/download/windows/