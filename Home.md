# DRAFT TTN Universal Node

(#LoRaWAN #The Things Network # TTN Universal Node  #ATmega 328p #RFM95W #1 Wire Busses #I2C #DHT11)

### Evaluation Board with nice Enclosure, providing plenty diffrent ports

# Introduction

I wanted a universal Node for The Things Network that provides diffrent ports for diffrent Purposes.
Because I don´t really like Breadboards I decided to design a little PCB that fits in a suitable enclosure. You can find the EAGLE-Files [here.](https://github.com/jossiTech/TTN-Node-P3/tree/master/Eagle-files) 

The PCB provides the following Ports:

* 1-Wire-Bus
* I2C
* Relais Port
* DHT11 / DHT22 Socket for temperature and humidity
* USB-B-Port for Input voltage
* Socket to connect an FTDI-Module for uploading new sketches
* SMA-Connector for Antenna

The node consist of an ATmega328p Microcontroller and a RFM95W Radio to communicate with „The Things Network.“ The RFM95W-Radio-Model use 3.3 Volt, fortunately the 328p Microcontroller can also operate with 3.3V, so no level shifting is necessary.
 
You can find the suitable enclosure for the PCB easily by searching for "strabubox 524"
I have ordered a few PCBs from [Eurocircuits](https://www.eurocircuits.com/) and a few sets of components of my favorite chinese distributer. If you´re interested in the PCB or the PCB with the components and the enclosure you can find it on [Tindie.](https://www.tindie.com/stores/jossitech/)

[Here](https://github.com/jossiTech/TTN-Node-P2/tree/master/code) you can find the sketch that work fine for the board, feel free to use and modify it for your needs.

I descirbed HERE (add LINK) a straightforward way to visualize 4 temperatures and the humidity on Cayenne.






- The 328P comes with a Arduino Bootloader xyz
- Choose Arduino Nano 328P in the IDE when uploading new sketches
