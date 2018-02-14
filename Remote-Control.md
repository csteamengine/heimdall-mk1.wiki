# Remote Control
For this project, I wanted to make the entire thing from scratch, and this meant making the remote control as well. A friend of mine recently completed a [Nintendo Switch look-alike build](https://timee1994.weebly.com/nintimdo-rp.html) using a Raspberry Pi, and his design inspired me. I decided to make my controller with the same case and display so that I could have [wireless FPV](https://github.com/csteamengine/customQuadcopter/wiki/FPV-System) as well as a comfortable design that was intuitive, and stylish. It has definitely occurred to me that flying a quadcopter with a regular video game joystick may not be the best method, but that might be an issue I tackle with Heimdall Mark II. 

TODO: Add links to these products
# Parts
* Arduino Nano
* NRF24L01
* MPU6050 Gyro
* Perfboard
* Various wires and jumper cables
* [Offbrand Wii Controller](https://www.amazon.com/gp/product/B004JKZUJI/ref=oh_aui_detailpage_o03_s01?ie=UTF8&psc=1)

# Steps
Since this project requires a lot of pins on the Arduino to be used, I needed to free up some space, so the first step was to solder the ISCP pins onto the Arduino to be used to control the radio module. This right off the bat freed up 5 pins, which I could now use for controlling ESC's, servos, or any other peripherals I wanted. The wiring diagram for the flight controller can be found below. I will update it as I make changes to it, or if I add another peripheral. In the meantime, the following instructions are the steps that I followed while attempting to create this controller.

1. The first thing I did, was get my hands on a cheap off brand Wii controller that I didn't feel bad about tearing apart. I tore it apart and inspected all the wires and circuit boards to try and figure out how everything on there worked. I realized that it used conductive silicon buttons, which would be too hard to reuse in my controller, so I mostly ended up ditching those and only using the joysticks and button caps. 
2. Once I had the joysticks and button caps, I had a friend of mine 3d print the orange case for me, so that I could start mounting and testing buttons in it. 
3. Before I started testing buttons, I wanted to make sure that the radio modules would work, so I wired two NRF24L01 modules up to two Arduino Nano's, and wrote a test script to make sure that I could get them to communicate. I simply passed the string 'Hello World!' from one module to the other, and printed it out on the screen. The wiring schematic that I originally found had me using the pins on the side of the Arduino for the MISO, MOSI, and SCK pins, but I found that I could instead use the set of 6 ISCP pins on the end of the Nano for those purposes, this freed up 3 pins for use with buttons.   
4. I started by mounting the joysticks and soldering leads onto them for testing. I wrote a simple script to read the joysticks analog input 


TODO: Create and add wiring diagram

# Price Breakdown

# Case
The case was printed by a friend of mine, using the Prusa i3 mk2s 3d printer. The case was designed by another friend of mine for his [Nintimdo RP Project](https://timee1994.weebly.com/nintimdo-rp.html). Files for the 3d models can be found on his site. The case was printed in 4 parts due to size limitations of the Prusa, but if you have a large print bed, there are complete files for printing the case in only 2 pieces.

After printing the case, I attached the quarter sections using standard metal dowel pins, and super glue. The bottom half has a mount for a standoff and screw to pull the quarters together. Once I had the top half and the bottom half assembled, I glued the standoffs onto the top half so it could be screwed to the bottom half. I actually printed and assembled the case fairly early in the process so I had something to mount all the buttons onto for testing. Ideally, I would have had my own printer so that I could make the case customized for my needs, but sadly that is not the case.

# Images 
