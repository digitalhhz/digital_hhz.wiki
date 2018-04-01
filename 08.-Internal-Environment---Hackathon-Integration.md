## Hackathon Status

At the end of the June 2017 IoT Hackathon at HHZ, two sensor-based projects were presented: FarbenFroh and StayFocussed.

FarbenFroh GitHub: https://github.com/AnnaG18/IoT-Hackathon_reactiveEnvironment

StayFocussed GitHub: https://github.com/jules185/IoT_Hackathon/wiki


## Approach to Integration

In order to more permanently roll out the two projects in the new digital environment at HHZ, it was decided to integrate both Hackathon projects into a single IoT application for the HHZ.


## Current Architecture and Implementation

### Changes in Design

As both teams used different sensors (FarbenFroh: temperature, CO2 and humidity; StayFocussed: brightness and CO2), the projects had to be adapted as to use the same unified set of sensors which we put in place in the rooms at HHZ. Also, for the CO2 sensor used by both teams, the range of values to be considered normal was defined differently. Therefore, the general definition of which sensor values would represent a conductive working environment needed to be redefined so they could be applied to the unified version of the Hackathon projects.

The following definitions of an optimal working atmosphere were thus agreed upon:

```
* Temperature: 18-24 °C
* Humidity: 40-60 %
* CO2: (600-)1000 ppm
* Light: 400-800 lux
```

Also, the scoring model for the StayFocussed break score is now calculated as follows:

```
* Temperature: 10 points per °C outside of range
* Humidity: 10 points per every 5% out of range
* CO2: 5 points per every 100 ppm (exceeding 600 ppm)
* Light: 5 points per every 50 lux (below 800)
* Break Requests: 5 points per each request
* Timer: 1 point per minute

Overall Break Score: 180 points
```

The Overall Break Score is set to 180 points. Any increase beyond 180 points will trigger the break recommendation.

Another difference was the sensor input considered for even extracting these values. StayFocussed used a single sensor for each value it needed while farbenfroh worked with a mean across all available sensors in the room. It was chosen to stick with the latter method for this implementation, as it might help avoid random variations due to the position of a sensor in the room and it uses a broader set of data as a foundation.

It was decided to keep control over the Lecture Status with the professor. The lecture can currently only be switched on and off via the Home Assistant Dashboard or via the Telegram Bot iff the Professor previously was listed as a privileged user in the script. 

As per the Philipps Hue, which was used in both projects, it was decided to primarily focus on its usage as was intended in the FarbenFroh project. The lamp will show the colors indicating the current room situation to the room’s occupants. It will only shortly interrupt its FarbenFroh-designated behaviour in order to flash red to signal an alert if the boundary values are exceeded and an alarm in StayFocussed was triggered.


### Changes in Home Assistant

The Home Assistant Dashboard had to be adapted to the new environment, as different sensors were used in the Digital HHZ than in the Hackathon. It was however kept as similar as possible, including the lecture button and lecture timer necessary for the break scoring in StayFocussed. It can be found under the tab “StayFocussed” in HomeAssistant.

### Changes in Python Scripts

The first obvious edit to be made was to not need to start two unconnected python scripts, but rather control the entire orchestration from a single point. To that end, the code from both Hackathon projects was rewritten into three different python files – one containing the Telegram Bot logic (TelegramBotSkript.py), one containing the Home Assistant and Philipps Hue interaction from FarbenFroh (farbenfroh.py) and one for the orchestration between Home Assistant and the Bot (IoT_Projekt_join.py). The last script is also the only one that needs to be actively executed as it imports the functions of the two former scripts. 

In order to make the three scripts work together more efficiently and to increase reusability, it was decided to implement both farbenfroh and the StayFocussed Bot as classes instead of merely having a procedural script.

Lamp and Notifications had to be made to work synchronously in order to convey the same information as per the new boundaries defined (see section “Changes in Foundational Approach” above). That means, when a value is exceeded now, the according color will be displayed by the Philipps Hue as well as an alert sent via the StayFocussed Bot. To that end, a new function to react to the brightness values was written for farbenfroh as well as a function for alert messages concerning the in StayFocussed previously not included values of humidity and temperature.

Furthermore, the parts of the script originating in StayFocussed were adapted to farbenfroh in the sense that they now use the Home Assistant Python API for communication with Home Assistant as opposed to the previously used REST API.

### Additional Details

For additional details please see the comments in the scripts themselves or check out the GitHub pages of each of the original projects.


## Further Ideas for Adaptation

The solution that is currently in place could of course be extended further. For example, integrating the motion sensors which have already been put in place at HHZ but are not currently included in the Hackathon projects could be a valid next step. That way, the system could only send updates to registered students while the room is actually in use. 

Also, it might be possible to integrate the coffee machine. A well-liked idea is to be able to place orders for coffee during the lecture and send them to the coffee machine just before the break starts. This would also be an interesting way to extend the Digital HHZ to further include the Bosch Home Connect machines currently at HHZ.

By integrating Relax or the Google Calendar, the monitoring of the working environment could also be made smarter by making the information when which rooms are actually in use available to the system. This might also provide an opportunity to automatically become authorized to send break requests, simply by being registered as an attendee to the lecture in a specific room.