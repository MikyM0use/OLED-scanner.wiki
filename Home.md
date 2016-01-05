The goal of this project is to develop a simple "scanner", The idea is to change channel on which the RX module is receiving by the Arduino and measures the RSSI (Received Signal Strength Intensity) of each 5.8ghz channel.

Stages to success:

[Connection diagram](Connection diagram) - General idea

[Getting started ](Getting started ) - SPI mod for the RX module

[Arduino connection](Arduino connection) - Controlling the RX by the Arduino and measure the RSSI

[Voltage divider](Voltage divider) - Check battery status

##Connection diagram



##Getting started - SPI mod

On the RC305 the frequency is changed by using a series of dip switch, but it would be useful if we can change the frequency via software... luckly, the RX module is based on the IC RTC6715, which allows us to use an SPI protocol to change the frequency. But Before that, we need to explain to the RTC6715 to get rid of the dip switch. This is accomplished by removing a resistor inside the RX module...

First of all, you need to open the RC305 module, it will be similar to this:

![rx5808_hack1](https://dl.dropboxusercontent.com/u/9124521/OLED-scanner/Photos/RC305_nocase.jpg)

next, carefully remove the RX module shield
![rx5808_hack2](https://dl.dropboxusercontent.com/u/9124521/OLED-scanner/Photos/RC305_opened_original.jpg)

next, remove the resistor marked by the arrow
![rx5808_hack3](https://dl.dropboxusercontent.com/u/9124521/OLED-scanner/Photos/RC305_opened_arrow.jpg)

next, close all again.

##Arduino connection

##Voltage divider