# Introduction
This page has the purpose of explaining what is needed and how to build the basic in order to implement your own home automation system.

# The setup
Here is the big picture on what your home automation system will contains.
![](https://github.com/WSNhub/MySensorsGateway/wiki/wsn_overview.jpg)  
It contains 3 main parts:  
1. The controller  
It orchestrates the whole network. It runs for instance OpenHab and a MQTT server in order to control and report your network.  
2. The gateway  
The gateway is the bridge in between the RF network and the Wifi network.  
3. The nodes  
A node can be a temperature sensor or a switch light controller. This is were you your creativity can be used in order to make your network having the functionality you like.

# Buying guide
This section will list where you can find all the elements to build your own home automation system. The best prices can be found on [AliExpress](https://www.aliexpress.com). But since this is coming directly from China by boats, it takes usually 2 weeks (sometimes a month if your are hitting some Chinese vacation) before your order arrives. If you want faster delivery time, you can also check on E-bay.

The following section will give link for AliExpress.

## The controller
There is not really a specific platform to run OpenHab and MQTT. However, it is recommended to have something that is running 24/7 otherwise your home automation system won't be accessible. For that purpose, a Raspberry PI or equivalent can do the job. If you have a NAS at home, this can also be a good candidate. For test purpose, your PC can be used. Later on on this wiki, it will be explained how to install and configure MQTT.

## The gateway
Here is the list of the material you need to have in order to build the gateway. Be careful that the PCB case is not on AliExpress. We usually buy it from Action
* SWIG pcb (contact MCC to buy one)
* ESP8266 ([AliExpress](https://www.aliexpress.com/item/Free-Shipping-5pcs-lot-ESP8266-serial-WIFI-model-ESP-12-ESP12-Authenticity-Guaranteed/32251346557.html?spm=2114.13010608.0.0.TD48aJ))
* NRF24 ([AliExpress](http://s.click.aliexpress.com/e/6eUfqRjiM))
* Resistor set (10Ohm to 1MOhm) ([AliExpress](https://www.aliexpress.com/item/Free-Shipping-Metal-Film-Resistor-600-Pcs-1-4W-1-30-Kinds-Each-Value-Assortment-Kit/32550644509.html?spm=2114.13010608.0.0.TD48aJ))
* Capacitor set (1µF to 220µF) ([AliExpress](https://www.aliexpress.com/item/120pcs-12-value-kit-1uF-470uF-Electrolytic-Capacitor-Package-1UF-2-2UF-3-3UF-4-7UF/1856356672.html?spm=2114.13010608.0.0.TD48aJ))
* Power supply (HLK-PM01) ([AliExpress](https://www.aliexpress.com/item/Free-Shipping-HLK-PM01-AC-DC-220V-to-5V-mini-power-supply-module-intelligent-household-switch/32456435567.html?spm=2114.13010608.0.0.VJDLd0))
* Vertical Slide switch (50 pieces) ([AliExpress](https://www.aliexpress.com/item/50-Pcs-3mm-High-Knob-3P-2-Position-1P2T-SPDT-Vertical-Slide-Switch-0-5A-50V/32365206555.html?spm=2114.13010608.0.0.h0YYuA))
* Push button switch (30 pieces) ([AliExpress](https://www.aliexpress.com/item/6-6-4-3mm-30-pcs-for-Tact-Switch-Push-Button-Tactile-Pushbutton-LCD-Screen-Monitor/32265441918.html?spm=2114.13010608.0.0.oN8CLv))
* RS232 connector
* PCB case (to be found in Action)
* Slow blow fuse ([AliExpress](https://www.aliexpress.com/item/Free-Shipping-one-lot-50pcs-2A-250V-3-6x10mm-Axial-leade-Fuses-Glass-Slow-Blow-2/1608305642.html?spm=2114.30010308.3.178.VFb36X&ws_ab_test=searchweb0_0,searchweb201602_2_10065_10068_10069_10084_10083_10017_10080_10082_10081_10060_10061_10062_10056_10055_10054_10059_10078_10079_10073_10070_421_420_10052_10053_10050_10051,searchweb201603_9&btsid=c39c37be-2cca-434d-8b57-0ce7d8e44374))

## The node
For this node, the buying guide is including a breadboard, a temperature sensor and some diode. With this, you'll be able to make your proof of concept working before making the final version of your own node.
* Kit (Breadboard + power supply adapter + jumper cables) ([AliExpress](https://www.aliexpress.com/item/3-3V-5V-MB102-Breadboard-power-module-MB-102-830-points-Solderless-Prototype-Bread-board-kit/32219528385.html?spm=2114.13010608.0.0.if3dH8))
* Power supply 12V ([AliExpress](https://www.aliexpress.com/item/1Pcs-DC-5V-2A-2000mA-AC-100-240V-Converter-Adapter-Power-Supply-EU-Plug-DC-5/32317553020.html?spm=2114.13010608.0.0.afHjC7))
* Arduino Nano ([AliExpress](https://www.aliexpress.com/item/With-the-bootloader-Nano-3-0-controller-compatible-for-arduino-nano-CH340-USB-driver-NO-CABLE/32341832857.html?spm=2114.13010608.0.0.I0ZANz))
* Led diode Mix ([AliExpress](https://www.aliexpress.com/item/500Pcs-lot-3MM-LED-Diode-Kit-Mixed-Color-Red-Green-Yellow-Blue-White/32568906277.html?spm=2114.13010608.0.0.NBRvuT))
* Temperature sensor ([AliExpress](http://s.click.aliexpress.com/e/MBYvZ337I))
* NRF24 ([AliExpress](http://s.click.aliexpress.com/e/6eUfqRjiM))
* Resistor set (10 Ohm to 1 MOhm) ([AliExpress](https://www.aliexpress.com/item/Free-Shipping-Metal-Film-Resistor-600-Pcs-1-4W-1-30-Kinds-Each-Value-Assortment-Kit/32550644509.html?spm=2114.13010608.0.0.TD48aJ))
* Capacitor set (1µF to 220µF) ([AliExpress](https://www.aliexpress.com/item/120pcs-12-value-kit-1uF-470uF-Electrolytic-Capacitor-Package-1UF-2-2UF-3-3UF-4-7UF/1856356672.html?spm=2114.13010608.0.0.TD48aJ))

Note: the resistors, capacitor and NRF24 chip can be reused from the gateway buying list