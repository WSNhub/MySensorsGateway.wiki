#Introduction
Started as a pure bridge between the MySensors RF nodes and the OpenHab controller, this piece of software has grown towards a Smart Gateway, capable of more than just being a bridge. The hardware to run this code on is the ESP8266 wifi module.

Features now include:
* locally attached I/O without the need of a node
* be a time source for the RF network when a hardware RTC is available
* store data on an SD card and retrieve it (custom web pages, logging,...)
* a scripting engine that allows adding of rules triggered by input/output state changes
* over-the-air (OTA) upgrades
* ...

#The Mysensors reference setup
The wireless sensor network targetted by this project consists of 3 main parts:
* Sensor- and actuator nodes, basically Arduino-like modules, with a NRF24l01+ module for access to the RF network, and sensors and/or actuators attached to them.
* A gateway to bridge the RF network and the wifi network, which can be made smart by enabling extra features.
* A controller to orchestrate everything, like making actuators react on sensor events. In the reference setup OpenHab is chosen as controller.

[[wsn_overview.jpg|alt=overview]]



#Hardware
There are 2 types of platforms that need to be mentioned. The "real product" platform which can be deployed, and a prototyping platform that is used for development, testing and firmware validation.

#Toolchain

#Software
