# _∽build the Rampette device~_
# Introduction
A solution for disabled persons accessibility to shops and buildings where presence of an operator is needed, could be this electronic project. Actually you can adapt the same concept to many different issues, like being on call for your son, or knew when your pet is coming back to home.

# B.O.M.

On Adafruit IoT online shop [[https://www.adafruit.com/category/342]] you can buy the components to assemble the kit:
* one ADAFRUIT FEATHER M0 BLUEFRUIT LE [[https://www.adafruit.com/product/2995]]
* one ADAFRUIT LORA RADIO FEATHERWING - RFM95W [[https://www.adafruit.com/product/3231]]
* one ADAFRUIT FEATHER 32U4 RFM95 LORA RADIO [[https://www.adafruit.com/product/3078]]

Then you also need some other more common components:
* a push-button suitable to be applied on the 3D printed case, or any push-button you would like to use if your case is different
* a LED
* two 220 ohm resistors 
* two 1 KΩ resistors 
* A little push-button for PCB
* a piezo-speacker like this one [[https://www.sparkfun.com/products/11089]]
* a NPN transistor like 2N3904
* a SPDT slide-switch with three terminals like this one [[https://www.sparkfun.com/products/14330]]
* a vibration motor like [[https://www.sparkfun.com/products/8449]]
* a diode like 1N4001 
* a few centimeters of digital RGB LED strip like this one [[https://www.adafruit.com/product/1376]]
* two Lithium Ion Batteries, like [[https://www.sparkfun.com/products/13854]]

# Transmitter
The transmitter device is composed by two modules (FEATHER M0 BLUEFRUIT LE and LORA RADIO FEATHERWING), which can be overlapped one each-other and connected together as in the picture.

<img src="https://cdn-shop.adafruit.com/970x728/3231-06.jpg" width="500">

To understand the circuit and where to connect LED, resistors and button, see following scheme. Blue and red wires on the breadboard match with positive and negative poles of power source, usually a Li-Po rechargeable battery.

<img src="https://github.com/opencarecc/rampette/blob/master/chiamata/iteration2/trasmitter/campanello_schematics.png" width="400">

# Receiver
The receiver is the FEATHER 32U4 RFM95 LORA RADIO module you see in the picture, and you need to connect to it some more components, as the speaker, the switch, and an RGB LED strip.

<img src="https://cdn-shop.adafruit.com/970x728/3078-04.jpg" width="500">

Like as for the transmitter you can follow the circuit diagram to understand where to solder wires.

<img src="https://github.com/opencarecc/rampette/blob/master/chiamata/iteration2/receiver/ricevitore.png" width="750">

# Code
You should now upload the code to your devices by USB cable. To do that follow these simple steps:
* Install Arduino IDE [[https://www.arduino.cc/en/Main/Software]]
* Set up Arduino IDE as explained here [[https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module/setup]]
* Possibly you have to install driver for Windows 7 as described here [[https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module/using-with-arduino-ide#install-drivers-windows-7-only]]

# 3D printed cases
We designed a pair of containers for both transmitter and receiver. You can easily print them if you have a 3D printer at home, otherwise you can ask a MakerSpace for help.

<img src="https://lh6.googleusercontent.com/5OCcyfQF2WJV8vJNm2ohzblIEx4ZfQ0asF2NHexws-fIlbZ89dsltqgaSliNYyq-xhVnCwCJQo_jUqw=w1600-h769" width="500">

You can download .STL files for cases here:
* Transmitter: [[https://drive.google.com/open?id=0B0qvUw7NPWMFcXpaM3FrT0FPRUU]]
* Receiver: [[https://drive.google.com/open?id=0B0qvUw7NPWMFYXB0amtlNGIwOVk]]

...