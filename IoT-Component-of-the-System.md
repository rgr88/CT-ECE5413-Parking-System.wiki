## Data Acquisition Side
When our Data acquisition pi receives data over serial from the Arduino, it’s goal is to forward that data to the cloud. To do this it converts the two sets of sensor data into a JSON string. The pi then uses a node.js server authenticated by the cloud to POST this JSON to the Samsung ARTIK Cloud using an HTTP request.

![](https://github.com/rgr88/CT-ECE5413-Parking-System/blob/master/Misc/Running%20Server.png)

<br>

## Data Relay and Display Side
Meanwhile, the Adafruit Huzzah wirelessly connects with the Samsung ARTIK Cloud using an MQTT protocol. Once the Huzzah provides the necessary authentication, it subscribes to actions that are being published on the cloud - namely the updating sensor data. The device ID of the Huzzah is provided within the subscription request for authentication. Once the subscription request is made, the Huzzah is automatically updated through the MQTT Protocol, no need to constantly be submitting requests.

![](https://github.com/rgr88/CT-ECE5413-Parking-System/blob/master/Misc/IoT%20Server.png)