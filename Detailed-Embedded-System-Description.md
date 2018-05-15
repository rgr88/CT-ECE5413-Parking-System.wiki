## Detailed Embedded System Description

The parking system can be broken up into two main sections. For ease of keeping track of things, we are going to call them the ‘Data Acquisition’ component and the ‘Data Relay and Display’ component. 

<br>

### Data Acquisition - Parking space based system - Pi + Arduino system

<br>

![](https://github.com/rgr88/CT-ECE5413-Parking-System/blob/master/Misc/Data%20Acquisition.png)

In order to check whether or not a parking spot has been filled, we use Ultrasonic Sensors to detect for vehicles. The sensors emit ultrasonic waves at frequencies of up to 40000 Hz which then bounce back from objects to a receiver. Distances can be calculated based on the speed of the waves and the time taken for the waves to be received. Using this logic, we can accurately check if a vehicle is parked in a spot or not. 

An Arduino microcontroller controls the sensors in real time. Each sensor is hooked up to a digital pin on the Arduino. The Arduino then constantly polls data from the sensors in order to check the parking spot availability in real time. 

These values are then transmitted over a serial connection to a Raspberry Pi. The Raspberry Pi segregates these values into individual variables which are then sent to a Samsung Artik IoT Cloud Server using a node server that is locally running on the pi.

<br>

![](https://github.com/rgr88/CT-ECE5413-Parking-System/blob/master/Diagrams/Data%20Acquisition.png)

<br>

### Data Relay and Display - Central Control System - Huzzah + Arduino system

<br> 

![](https://github.com/rgr88/CT-ECE5413-Parking-System/blob/master/Misc/Data%20Display.png)
On the other side of the system, we use an Adafruit Huzzah Feather microcontroller in order to control multiple aspects of the system. The Huzzah is a WiFi enabled microcontroller that speaks directly with the Samsung Cloud to retrieve data. Once the data is received from the server regarding the parking space availability, we use an OLED screen to display the actual availability of the spots in real time. 

Once an empty parking spot is detected, the Huzzah communicates with an Arduino using a digital pinout on the huzzah side, and a pin in on the Arduino side. A SIM900 GSM modem is connected to the Arduino which sends out text messages to subscribed phone numbers when a slot is available. When the spot is filled, the SIM900 is used to send a message to users notifying them that the lot is currently full. 

<br>

![](https://github.com/rgr88/CT-ECE5413-Parking-System/blob/master/Diagrams/Data%20Relay%20and%20Display.png)


