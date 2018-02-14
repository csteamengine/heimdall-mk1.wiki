# Quadcopter
For the body of the quadcopter, I used a 3d printed frame that I designed, so that I could have a sleek, lightweight body to protect all the electronics. I added legs to the wings so that the drone was high enough up to attach the camera to the bottom. The 

# Flight Controller
For the flight control software, I am using a modified version of the MultiWii Arduino program. I modified it so that I could send custom command through the radio modules, as well as output commands through the serial port which was connected to the Raspberry Pi FPV system. Some examples of custom commands I might want to send would be to take a snapshot, or pivot the camera up or down. 

TODO: Add links to these products
# Parts
* Arduino Nano
* NRF24L01
* MPU6050 Gyro
* Perfboard
* Various wires and jumper cables

# Steps
Since this project requires a lot of pins on the Arduino to be used, I needed to free up some space, so the first step was to solder the ISCP pins onto the Arduino to be used to control the radio module. This right off the bat freed up 5 pins, which I could now use for controlling ESC's, servos, or any other peripherals I wanted. The wiring diagram for the flight controller can be found below. I will update it as I make changes to it, or if I add another peripheral.

# Future Goals
* Extendable/retractable landing gear
* Pivotable Camera Mount
* Frame Mounted LED Animations

TODO: Create and add wiring diagram

# Price Breakdown

# Images 