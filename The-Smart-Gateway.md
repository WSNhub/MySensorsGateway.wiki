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

#Building the firmware
Building the firmware can be done in a few steps. First of all the repository should be cloned.

    git clone https://github.com/WSNhub/MySensorsGateway.git

Next step is to fetch all libraries like Sming, the MySensors and SD card library. This is automatically done when executing the setup script.

    cd MySensorsGateway
    ./setup.sh

Now that the setup is done, a simple "make" will build the source. When this is done, the 3 firmware files are ready.

    make

#Flashing the firmware
The first time an ESP8266 needs to be flashed via an USB cable. A simple "make flash" will transfer the images by using esptool, a tool that is incorporated in the toolchain.

    make flash

It is also possible to do the flashing manually bu using esptool directly. It is however important to use the correct arguments here.

    /opt/esp-open-sdk/esptool/esptool.py -p /dev/ttyUSB0 -b 115200 write_flash -ff 40m -fm qio -fs 32m 0x00000 out/firmware/rboot.bin 0x02000 out/firmware/rom0.bin 0x100000 out/firmware/spiff_rom.bin


After that the firmware can be flashed over-the-air. The gateway will download the firmware via HTTP from a webserver.
