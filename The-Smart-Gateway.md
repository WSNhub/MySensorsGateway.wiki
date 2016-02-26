#Introduction
Started as a pure bridge between the MySensors RF nodes and the OpenHab controller, this piece of software has grown towards a Smart Gateway, capable of more than just being a bridge. The hardware to run this code on is the ESP8266 wifi module.

[[https://github.com/WSNhub/MySensorsGateway/blob/master/img/wsn_overview.jpg|alt=overview]]

Features now include:
* locally attached I/O without the need of a node
* be a time source for the RF network when a hardware RTC is available
* store data on an SD card and retrieve it (custom web pages, logging,...)
* a scripting engine that allows adding of rules triggered by input/output state changes
* over-the-air (OTA) upgrades
* ...

#Hardware
There are 2 types of platforms that need to be mentioned. The "real product" platform which can be deployed, and a prototyping platform that is used for development, testing and firmware validation.

#Toolchain

#Software
