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
To build firmware for the ESP8266 a toolchain is required. A toolchain contains a compiler specifically for that CPU and the SDK with contains source and blobs containing the core code to get the chip up and running.
As there is a growing community around ESP8266, there are a few alternative toolchains assembled by enthousiasts. First of all there is the esp-open-sdk which allows you to build a toolchain from source, and should be supported on Windows (cygwin), Mac and Linux. Another variant, which this project uses for automated builds on Travis-ci is the esp-alt-sdk. The esp-alt-sdk needs you to fully compile it, the second one comes in compiled form and only needs to be extracted. Both should allow you to build the gateway source. The below examples are for Ubuntu, but other OSses should work similarly.

##esp-open-sdk
Install dependencies:

    sudo apt-get install make unrar autoconf automake libtool gcc g++ gperf flex bison texinfo gawk ncurses-dev libexpat-dev python sed python-serial srecord bc

Fetch the esp-open-sdk repository and start building (make you have write access to /opt):

    cd /opt
    git clone -- recursive https://github.com/pfalcon/esp-open-sdk.git
    chown -R <your-user> esp-open-sdk/
    cd esp-open-sdk
    make STANDALONE=y # It will take a while...30+ minutes

##esp-alt-sdk
The esp-alt-sdk comes in compiled form, so the only action needed is download and unpack. This is the sdk used for automated builds so as long as the build is not broken you can be sure that your local build will work fine with this sdk.

    Download from https://bintray.com/kireevco/generic/esp-alt-sdk/1.5.0/view

For simplicity also put it in the directory /opt/esp-open-sdk. True, this is ugly but it makes it easier to start building the source code. If the path is different, some scripts have to be patched. So ugly will do for now.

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

#Checking what's going on
    python -m serial.tools.miniterm /dev/ttyUSB0 115200