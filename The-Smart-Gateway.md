#1) Introduction
Started as a pure bridge between the MySensors RF nodes and the OpenHab controller, this piece of software has grown towards a Smart Gateway, capable of more than just being a bridge. The hardware to run this code on is the ESP8266 wifi module.

#2) Features
###Over-the-air (OTA) upgrades
The ESP8266 comes with a 4MB flash chip. In the boot loader (rboot) this is divided in 4 parts. 2 of the parts are used to store firmware, to other for a read-write file system. Because there are 2 locations for firmware and only one is used at a time, this allows us to download a new version of the firmware to the unused location, do some verification and if all is well reboot into the new location. If at all the upgrade would fail, no harm would be done as the current firmware is still untouched.
###Web-based configuration
As explained above, there are 2 locations to store a read-write file system. Only one of them is used at a time and it is flashed together with the firmware. This file system is used to store the settings you make, but also holds the html webpages needed for web-based configuration. This file system is built together with the firmware and the html pages are also in the repository in the spiffs directory.
###Built-in access point
The ESP8266 can connect to your network, get an IP over DHCP and as soon as that is done you can access the web-based configuration from there. But until you have configured your network SSID and password, the ESP can not connect to your network. So for that an access point is enabled inside the ESP to which you can connect to do the initial configuration. You will notice an SSID in the form of "MySensors gateway <unique id>". As soon as you are connected to that access point you can browse to http://192.168.4.1 to reach the configuration pages. Initially there is no protection on it, but you can configure a WPA key for it. 
###Be a MySensors gateway
Above all, we need a gateway between the RF nodes and the OpenHab controller which can be reached through wifi. Well if it's not reachable through wifi what would be the point right?
###Provide I/O in the gateway itself
Although not foreseen in MySensors itself, this Smart Gateway provides a way to connect I/O extenders locally. In theory up to 8 MCP23017 16-pin extenders good for 16 inputs or outputs each, and up to 8 PCF??? extenders good for 4 analog inputs each. This feature is useful in a topology where the gateway is collocated in the fuses cabinet where also relays are present. Adding an additional node there would just eat up space that scarce in there anyway.
###Be time-aware
The gateway accepts 2 types of Real-time Clock (RTC) chips. This kind of chip allows the module to keep track of time. One application of that is that the gateway can be a time source towards the RF nodes. Some nodes potentially require time knowledge to do time-based actions. Another future use of this will be explained below.
###Allow scripting
This Smart Gateway comes with a scripting engine. It is basically a JavaScript interpreter that allows execution of code to interact with the RF network. Imagine you have one node that is attached to a push button and one node that is attached to a relay controlling a light bulb. If the logic you want is "when I push the button I want the state of the relay to toggle" then it might overkill to let OpenHab handle that. In that case a simple rule could be scripted in the gateway so that the gateway handles the toggling of the relay state. Another reason to add this in the gateway might be that potentially the path between the gateway and the machine running OpenHab might get broken while you still want the light to toggle when pushing the button, no matter what. If no complex rules are required it would even be possible to add the controller functionality in the gateway, but you lose the almost unlimited capabilities of OpenHab. Also here time-based rules would require the presence of an RTC chip.
###Extend the internal storage with an SD card
As the ESP has a webserver incorporated, is can be nice to have the flexibility to add custom webpages outside of the internal flash chip. The size of the file system on that chip is smaller than 1MB, which does not leave you much space to add real webpages, let alone javascript or css files. To overcome this it is possible to load these from an attached SD card. The size of that card can be up to 2GB. We have not tried any bigger cards, maybe they do work but they might as well not work. Anyway 2GB would be enough for some webpages right?
Another use for these would be logging, although not implemented at this time.
###And many more
Obviously there are many cool things inside this firmware at this time, but the coolest ones are the ones you are going to add. So feel free to propose virtually anything, knowing you will have to defend your idea in front of a jury :-)
###In progress
MySensors message signing. Signing each and every message blocks replay attacks. In other words, nobody can spoof messages in your RF network.

#3) The Mysensors reference setup
The wireless sensor network targetted by this project consists of 3 main parts:
* Sensor- and actuator nodes, basically Arduino-like modules, with a NRF24l01+ module for access to the RF network, and sensors and/or actuators attached to them.
* A gateway to bridge the RF network and the wifi network, which can be made smart by enabling extra features.
* A controller to orchestrate everything, like making actuators react on sensor events. In the reference setup OpenHab is chosen as controller.

[[wsn_overview.jpg|alt=overview]]



#4) Hardware
###The NRF chip
The key part is the nrf24l01+. Do note that it has to be the + version! This one needs to connect to the right GPIO pins to make things work, both for the Arduino-based node and for the gateway.

[[nrfTop.png|alt=connection]]

The connection to the ESP is as follows:

    ESP8266    WeMos    Arduino    NRF24L01+    Comment
    GND        GND      GND        GND          Black
    3.3V       3.3V     3.3V       VCC          Red
    GPIO2      9        9          CE           Orange
    GPIO15     10       10         CSN/CS       Yellow
    GPIO14     13       13         SCK          Green
    GPIO13     11       11         MOSI         Blue
    GPIO12     12       12         MISO         Violet

###Prototyping
As there is some active development going on for the Smart Gateway, it makes sense to have a prototyping platform that allows you to test new code or images before deploying them to your actual MySensors network. The core developers try to run as many tests as possible before pushing new code, but there is no automated regression infrastructure yet. Only whether or not the code builds is validated using the https://travis-ci.org service.

There are many options for a prototyping platform. Either a bare ESP8266 on a breadboard, a NodeMCU, various ESP8266 breakout boards either with USB or without or the WeMos board. They all run this firmware, as long as the ESP is equipped with 4MB flash. Do note that it is megabyte, not megabit!
 
The WeMos platform is the most simple to use for prototyping as it has the formfactor of an Arduino uno and thus many shields fit on it. As the ESP does not have as many I/O pins as an Arduino, only a couple of shields make sense though.

[[d1_2.jpg|alt=wemos]]

When using this platform for prototyping, the best option is to also acquire a shield on which you can solder the nrf40l01+. This can either be the prototype board or the data logger shield. The first one allows you to add some room for breadboarding which allows you apart from the nrf40l01+ to add an I/O extender for example and the hardware signing chip. The latter gives you an SD card reader, a real-time clock (not the greatest one but for prototyping it will do) and still has room for the hardware security chip and an I/O extender.

[[proto.jpg|alt=wemos]]
[[logger.jpg|alt=wemos]]

###The real thing : "SWIG2" (Smart Wifi Gateway v2)
In the actual network obviously you would want a gateway in a nice enclosure rather than a bunch of packed electronics. This video shows an alternative [assembly video](https://www.youtube.com/watch?v=0iGbIRwIlpc&feature=youtu.be)

#5) Toolchain
To build firmware for the ESP8266 a toolchain is required. A toolchain contains a compiler specifically for that CPU and the SDK with contains source and blobs containing the core code to get the chip up and running.

As there is a growing community around ESP8266, there are a few alternative toolchains assembled by enthousiasts.

First of all there is the esp-open-sdk which allows you to build a toolchain from source, and should be supported on Windows (cygwin), Mac and Linux. 

Another variant which this project uses for automated builds on Travis-ci is the esp-alt-sdk. This sdk comes in compiled form and only needs to be extracted. 

Both should allow you to build the gateway source. The below examples are for Ubuntu, but other OSses should work similarly.

###5.1) esp-open-sdk
Install dependencies for Ubuntu:

    sudo apt-get install make unrar autoconf automake libtool gcc g++ gperf \
         flex bison texinfo gawk ncurses-dev libexpat-dev python sed python-serial srecord bc

Install dependencies for Kubuntu 15.10:

    sudo apt-get install make unrar autoconf automake libtool gcc g++ gperf \
         flex bison texinfo gawk ncurses-dev libexpat-dev python python-serial sed git srecord bc libtool-bin

Fetch the esp-open-sdk repository and start building (make you have write access to /opt):

    cd /opt
    sudo git clone -- recursive https://github.com/pfalcon/esp-open-sdk.git
    sudo chown -R <your-user> esp-open-sdk/
    cd esp-open-sdk
    make STANDALONE=y # It will take a while...30+ minutes

Extra steps required on CentOS (still not working due to ttyUSB0 not found!!!):

    #upgrade autoconf
    cd /tmp
    wget http://ftp.gnu.org/gnu/autoconf/autoconf-2.69.tar.gz
    tar xvfvz autoconf-2.69.tar.gz
    cd autoconf-2.69
    ./configure
    make
    sudo make install

    #install gperf
    yum install gperf

    #install makeinfo (textinfo package)
    sudo yum install texinfo

    sudo yum install help2man


You can now continue at 'Building the WSN firmware'


###5.2) esp-alt-sdk (optional)
The esp-alt-sdk comes in compiled form, so the only action needed is download and unpack. This is the sdk used for automated builds so as long as the build is not broken you can be sure that your local build will work fine with this sdk.

    Download from https://bintray.com/kireevco/generic/esp-alt-sdk/1.5.0/view
    
    For linux:
    mkdir /opt/esp-open-sdk
    cd /opt/esp-open-sdk
    >> extract here <<
    mkdir /opt/esp-open-sdk/esptool
    cp /opt/esp-open-sdk/util/esptool.py /opt/esp-open-sdk/esptool/esptool.py

    For OSX:
    Extract to /opt
    Rename to esp-open-sdk
    mkdir /opt/esp-open-sdk/esptool
    cp /opt/esp-open-sdk/util/esptool.py /opt/esp-open-sdk/esptool/esptool.py

For simplicity also put it in the directory /opt/esp-open-sdk. True, this is ugly but it makes it easier to start building the source code. If the path is different, some scripts have to be patched. So ugly will do for now.

####5.3) The esp-alt-sdk on Windows (Windows 10)
Installing the esp-alt-sdk ([https://github.com/kireevco/esp-alt-sdk](https://github.com/kireevco/esp-alt-sdk)).

I followed https://github.com/SmingHub/Sming/wiki/Windows-Quickstart. This guide is incomplete (at least in my case) and led to errors because wrong versions of libraries/tools are being downloaded.

So here is the sequence of commands that I executed:

#####Install Chocolatey
Open cmd as administrator (right-click -> run as admnistrator)

    @powershell -NoProfile -ExecutionPolicy unrestricted -Command "iex ((new-object net.webclient).DownloadString('https://chocolatey.org/install.ps1'))" && SET PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin

#####Add package repository
It might sometimes be needed to close//re-open the command window, so close/open terminal.

    choco sources add -name kireevco -source 'https://www.myget.org/F/kireevco-chocolatey/'

#####Install Sming
    choco install sming -y -source 'https://www.myget.org/F/kireevco-chocolatey/'

Notes:
Eclipse is 170 MB.
Installs:
Sming,
Eclipse,
esp2866-udk v2.0.8
The following directories have been created (maybe more?):
C:\Program Files\Eclipse Foundation,
C:\tools,
C:\Espressif

#####Install Sming Examples (optional)</h2>
    choco install sming.examples -y -source 'https://www.myget.org/F/kireevco-chocolatey/'

#####Configuration
You might want to configure your project before building. Edit Makefile-user.mk to the proper values

#####Confirm Environment
Make sure the MinGW make.exe is the only one in the path. This will correct most "make: *** No rule to make target" problems.
The `where make.exe` command should only show one make: `C:\Tools\mingw64\msys\1.0\bin\make.exe`.

*Important:* You need to close the command terminal and open a new one (as administrator), else there is no make.exe found!

    where make.exe

#####Fix the SDK 1.50 Problems
I skipped this step because I did not see any errors.

#####Build Sming Library
There are different options.

I choose to execute from the command line:

*Take care:* The `c:\tools\sming.core\Sming` does not exist, so I cd-ed into `c:\tools\sming\Sming`.

    cd c:\tools\sming\Sming
    make

I got the following error:

    c:\tools\sming\Sming>make
    C+ system/m_printf.cpp
    In file included from c:\tools\sming\sming\smingcore\network\ntpclient.h:8:0,
                     from c:\tools\sming\sming\smingcore\SystemClock.h:7,
                     from c:\tools\sming\sming\smingcore\smingcore.h:18,
                     from system/m_printf.cpp:10:
    c:\tools\sming\sming\smingcore\platform\station.h:36:25: error: 'SC_TYPE_ESPTOUCH_AIRKISS' was not declared in this scope
      SCT_EspTouch_AirKiss = SC_TYPE_ESPTOUCH_AIRKISS
                             ^
    make: *** [out/build/system/m_printf.o] Error 1

This error is solved by getting a newer SDK (UDK) version. (An upgrade `choco upgrade sming -y -source 'https://www.myget.org/F/kireevco-chocolatey/'` did not help.)

Get a newer SDK (UDK) version.

    Download it from http://programs74.ru/udkew-en.html (dl.programs74.ru/get.php?file=EspressifESP8266DevKit).
    
You get a .exe file: Espressif-ESP8266-DevKit-v2.0.9-x86.exe.

    Run the .exe.

Try to build Sming library again:

*Take care:* Do a clean rebuild else there are issues with older stuff hanging around.

    cd c:\tools\sming\Sming
    make rebuild

#####Install esptool2
The esptool2 creates the binary files that can be downloaded into the ESP device.

    Download the executable for Windows here: [https://dl.dropboxusercontent.com/u/5500141/esptool2.exe](https://dl.dropboxusercontent.com/u/5500141/esptool2.exe).
    Copy the file to a directory of your choice.
    Add this directory to the PATH. E.g. see: [http://www.computerhope.com/issues/ch000549.htm](http://www.computerhope.com/issues/ch000549.htm) for a how-to.

More info about the esptool2 at: http://richard.burtons.org/tag/esptool2/ or https://github.com/raburton/esp8266

#####Build Basic_Blink
Option 1: Build from Eclipse.

    Open Eclipse via "Sming Examples" Desktop link
      Note on the Desktop link:
        Link doel: "C:\Program Files\Eclipse Foundation\4.4.2\eclipse\eclipse.exe" -data "\Users\Johan\sming.examples"
        Link beginnen in: "C:\Program Files\Eclipse Foundation\4.4.2\eclipse"
      Close the Welcome window.
    Find Basic_Blink project
      Select the Basic_Blink project in the Project Explorer.
    Build (Click on the hammer symbol in the menu bar or Right-click the Basic_Blink project entry and select Build Project

Option 2: Build from the command line.

    cd C:\tools\sming.examples\samples\Basic_Blink
    make clean
    make all

You will have some .bin files now.

    0x00000.bin
    0x09000.bin

#####Connect an ESP8266 based device (I used a NodeMCU) via USB.
Check the COM port:

    devmgmt.msc

The NodeMCU appears on COM6.

#####Set the required parameters
The default COM port in the make flash command is COM3.

How to change this?

Per project in: C:\tools\sming.examples\samples\Basic_Blink\Makefile-user.mk

    ## COM port parameter is required to flash firmware correctly.
    ## Windows:
    Replace
    # COM_PORT = COM3
    with
    COM_PORT = COM6

My ESP8266 version needs SPI_MODE DIO (the default is QIO).

    ## Configure flash parameters (for ESP12-E and other new boards):
    Replace
    # SPI_MODE = dio
    with
    SPI_MODE = dio

*Note:* The default COM port is defined in C:\tools\sming\Sming\Makefile-windows.mk.
Do not change it because each connected device will have another COM port.

#####Flash the Device.

    Push the FLASH and RST buttons on the NodeMCU (else you will get an Exception: Failed to connect).
    make flash

*Note:* The exectuted command is: `/c/Espressif/utils/esptool.exe -p COM6 -b 115200 write_flash -ff 40m -fm dio -fs 4m 0x00000 out/firmware/0x00000.bin 0x09000 out/firmware/0x09000.bin`

Succes! The LED flashes. Also a terminal opens.

*Strange thing:* For further updates the push RST and FLASH button does not work anymore. I need to do a power-cycle while keeping the FLASH button pressed. Not very handy.
It looks as if the RST button does not work anymore. Hardware failure - not very likely.
Is it disabled in the loaded (Sming/SDK) based code???

*Note:* To use the build target `flash` from Eclipse:

    Right-click the project name -> Make Targets -> Build... -> flash -> Build.

###Serial connection to the ESP
When flashing is complete, a serial connection to the ESP will be set up. This allows you to enter commands to for example check the state of the ESP. The tool used for that is a python tool which probably is not installed on your system yet. First we are going to install pip for python, a tool that lets you easily install python extensions:

    sudo apt-get install python-pip

Next we install the actual pyserial extension:

    sudo pip install pyserial --upgrade

More information on this topic can be found on the adafruit website:
https://learn.adafruit.com/arduino-lesson-17-email-sending-movement-detector/installing-python-and-pyserial


#6) Building the WSN firmware

Building the firmware can be done in a few steps.

###6.1) Collecting sources and related libraries

Clone the master of the WSN gateway to your machine:

    cd /home/<your-user>
    git clone https://github.com/WSNhub/MySensorsGateway.git

Next step is to fetch all libraries like Sming, the MySensors and SD card library. This is automatically done when executing the setup script.

    cd MySensorsGateway
    ./setup.sh


###6.2) Building the firmware

Now that the setup is done, a simple "make" will build the source, resulting in 3 firmware files.

    make

If you want to re-synchronize with the master sources to get the latest changes do:

    git pull
    make clean


###6.3) Common pitfalls
* The pragma statements in the spiffy source

Some (older) compilers have a problem with the way the spiffy code is written. This is the tool used to assemble the file system on the ESP. One solution is to remove those #pragma statements. If that doesn't work out, feel free to reach out for help.

* Cannot open /dev/ttyUSB0: Permission denied

On linux, the user account you are flashing the image with needs clearance to use the serial port, in this case /dev/ttyUSB0. You can try this to resolve the access permission :

    sudo adduser <your_user_account> dialout
    sudo chmod a+rw /dev/ttyUSB0

###6.4) Flashing the firmware
The first time an ESP8266 needs to be flashed via an USB cable. A simple "make flash" will transfer the images by using esptool, a tool that is incorporated in the toolchain. Do note that on WeMos the flashing does not need any extra hardware manipulation while on other platforms it might be necessary to press a flash button while resetting the module. Once you found out what manipulation is needed, flashing comes down to: 

    make flash

It is also possible to do the flashing manually bu using esptool directly. It is however important to use the correct arguments here.

    /opt/esp-open-sdk/esptool/esptool.py -p /dev/ttyUSB0 -b 115200 write_flash -ff 40m -fm qio -fs 32m 0x00000 out/firmware/rboot.bin 0x02000 out/firmware/rom0.bin 0x100000 out/firmware/spiff_rom.bin

After that the firmware can be flashed over-the-air. The gateway will download the firmware via HTTP from a webserver.

For OSX the following is needed

    mkdir /opt/esp-open-sdk/esptool
    cp /opt/esp-open-sdk/util/esptool.py /opt/esp-open-sdk/esptool/esptool.py
    sudo easy_install pip
    sudo pip install pyserial --upgrade
    export COM_PORT=/dev/<wchusbserial**something**>

If you would like to increase the flashing speed, instead of using the serial interface you can use OTA. We've foreseen following command:

    upgrade http://<ip@-of-your-webserver>/firmware

At this location you should have stored the binaries that were build using 'make'. A possible webserver to be used would be "Apache".

###6.5) Tracing and debugging
The ESP always outputs debug information to the serial interface (USB). This information is useful to see what's going on inside the chip. As the chip will not always be connected to your computer, we added a telnet server on the chip so that you can connect remotely to get (part of) the debug information. The whole boot sequence would look like below:

    load 0x40100000, len 1640, room 16 
    tail 8
    chksum 0xc2
    load 0x3ffe8000, len 700, room 0 
    tail 12
    chksum 0x8a
    csum 0x8a
    
    rBoot v1.2.1 - richardaburton@gmail.com
    Flash Size:   32 Mbit
    Flash Mode:   QIO
    Flash Speed:  40 MHz
    rBoot Option: Big flash
    
    Booting rom 0.
    don't use rtc mem data
    {+TCP connection
    timeout updating: 70 -> 65535
    Server timeout updating: 40 -> 90
    +TCP connection
    timeout updating: 70 -> 65535
    Server timeout updating: 40 -> 900
    +TCP connection
    timeout updating: 70 -> 65535
    +TCP connection
    DebugClass Instantiating
    fs.start: size:256 Kb, offset:0x100000
    
    mount res: 0
    
    Commandhandlercommand help registered
    Welcome to the Stream Command executor
    Dbg    0.297 : Debug started
    Commandhandlercommand info registered
    Commandhandlercommand debug registered
    Commandhandlercommand restart registered
    Commandhandlercommand cpu registered
    Commandhandlercommand sd registered
    Commandhandlercommand js registered
    Commandhandlercommand showConfig registered
    Commandhandlercommand base-address registered
    Commandhandlercommand pong registered
    Station configuration was updated to: WsnAtWork
    Set AP configuration in background
    Commandhandlercommand upgrade registered
    mode : sta(18:fe:34:dc:0f:28) + softAP(1a:fe:34:dc:0f:28)
    add if0
    add if1
    dhcp server start:(ip:192.168.4.1,mask:255.255.255.0,gw:192.168.4.1)
    bcn 100
    f r0, Dbg    0.697 : No I/O expanders found
    Dbg    0.701 : No RTC found
    addUser: me 123
    '/' registered
    '/ipconfig' registered
    '/ajax/getSensors' registered
    '/ajax/removeSensor' registered
    '/mqttconfig' registered
    AP configuration was updated on system ready event
    scandone
    state: 0 -> 2 (b0)
    state: 2 -> 3 (0)
    state: 3 -> 5 (10)
    add 0
    aid 2
    cnt 

    connected with WSNatWork, channel 1
    dhcp client start...
    Dbg    3.856 : Wifi client got connected
    ip:192.168.0.177,mask:255.255.255.0,gw:192.168.0.1
    Dbg    6.553 : Wifi client got IP
    Dbg    6.560 : --> I'm CONNECTED
    
    gateway started, id=0, parent=0, distance=0
    
    UDP LocalPort: 4097
    UDP connect to 109.239.48.152:123
    time updated? 1
    Dbg    6.671 : Time after NTP sync: 28.02.2016 20:21:51

Apart from being useful for debugging, the serial/telnet interface has some commands built in. You can retrieve a list with the help command:

    MySensorsGateway > help
    CommandExecutor : executing command help
    Returning Delegate for help 
    
    HelpCommand entered
    Commands available are : 
    help | system | Displays all available commands
    info | System | Show system information
    debug | System | Enable or disable debugging
    restart | System | Restart the system
    cpu | System | Adjust CPU speed
    sd | System | Test SD
    js | System | Test JS
    showConfig | System | Show the current configuration
    base-address | MySensors | Set the base address to use
    pong | MySensors | link quality test
    upgrade | System | Upgrade the system
    MySensorsGateway > 

There is a useful "info" command that shows you some useful system information, like the MySensors base address used by this gateway.

    MySensorsGateway > info
    CommandExecutor : executing command info
    Returning Delegate for info 
    
    System information : ESP8266 based MySensors gateway
    Build time         : Sun Feb 28 13:17:21 CET 2016
    Version            : 13286f7-dirty
    Sming Version      : 2.1.0
    ESP SDK version    : 1.5.2(80914727)
    MySensors version  : 1.5.4
    
    Time               : 28.02.2016 20:29:54
    Free Heap          : 15904
    CPU Frequency      : 160 MHz
    System Chip ID     : dc0f28
    SPI Flash ID       : 1640c8
    SPI Flash Size     : 4194304
    
    RF base address    : a8a8e1fc00
    
    MySensorsGateway > 

After flashing a connection to the serial interface is automatically attempted. There is however a way to connect manually:

    python -m serial.tools.miniterm /dev/ttyUSB0 115200

When connecting fails (on modules with a cheap USB chip) a workaround that might work is:

    python -m serial.tools.miniterm /dev/ttyUSB0 9600
    <ctrl>]
    python -m serial.tools.miniterm /dev/ttyUSB0 115200

###6.6) The web configuration interface
When the system starts it starts a Wifi Access Point and a webserver. 

The SSID of the access point is composed out of "MySensors gateway" and the unique id of this system "System Chip ID". In the above example this results in "MySensors gateway dc0f28". Currently there is no way to change that, but it could be added. 

By default there is no password so you can connect to it and use the ip 192.168.4.1 for http and telnet.

The web configuration will allow you to set up your network configuration, an AP password and MQTT settings. 

When all is set up properly the gateway can connect to an MQTT server in order to communicate with the controller.

