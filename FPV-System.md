# FPV System
This system is broken into two parts, the transmitter and receiver. The transmitter is on board the quadcopter and is powered by a Raspberry Pi 2, and the receiver is on board the controller and is powered by a Raspberry Pi 2 (only because I already had one at the time of building). The system is built on top the EZ-Wifibroadcast pi image, with several modifications and additions that I will describe below. I am also writing a QT GUI to run on the receiver so that I can send special commands using the touchscreen (such as 'Take Picture' or 'Record Video'). The GUI will continuously display the live video feed in the back ground, but will have some unobtrusive buttons in the bottom right corner to execute the custom commands. 

# Transmitter
## Setup
Setup for the transmitter was incredibly easy, all that is required, is to flash the EZ-Wifibroadcast image to the pi, plug in the camera and USB Wifi adapter, and it should work out of the box. I customized it a little for my own purposes, but other than that, there is no _required_ configuration.

TODO: Add links to these products
## Parts
* Raspberry Pi 3 (With EZ-Wifibroadcast Image)
* ENKER USB Wifi Adapter
* Raspberry Pi Camera

### Total
## Wiring Diagram

# Receiver
## Parts
* Raspberry Pi 2 (With EZ-Wifibroadcast Image)
* ENKER USB Wifi Adapter
* Raspberry Pi 7 inch display
### Total
## Setup
Setup for the receiver was a bit more in-depth, because I wanted to make it portable, intuitive, custom, and cool looking. The receiver is located in the remote control for the quadcopter, and the 7 inch display is integrated into the case of the remote as well. This part of the project is not competed yet, but I will update this wiki as I make progress. The receiver is essentially a raspberry pi with the EZ-Wifibroadcast image, connected to the 7 inch display. Setup for the receiver is the same as the transmitter, save for a few extra customizations that I added on. So far, the only extra configuration I have done, is to comment out the on-screen-display stuff that comes by default with EZ-Wifibroadcast. The purpose of this was to reduce the amount of stuff on the screen, so that all I saw was the video feed and the GUI buttons I added with QT. 

To do this, just insert the micro SD card into your computer, and edit the osdconfig.txt file by commenting out any of the features you don't want. For me, this meant commenting out almost everything, and setting the text opacity to 0. 

TODO: add QTRPi stuff, and display stuff.

## Wiring Diagram

# Images
## Transmitter
## Receiver

