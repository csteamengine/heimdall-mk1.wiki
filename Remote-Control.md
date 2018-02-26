# Remote Control
![Remote Control](https://lh3.googleusercontent.com/Q-avzDcnQOT1t3rJqAZcaKSO-FIGuk5S3Revogxqb36jQcrH1GJ5YEb2sDPL3gTrGSg2OgylG5HvN64fPl4w_8P5lVyrO5hoA386R-twAamQhYL9uxGT0Tu8cIwGR1_xjgp0_2Tot1zoEBOluDfzb1E9rgjsI0nD_cFmuWyAZS5GiS118ebNXPitXY_2QEpOQURhUnVFRLNFkHQ7qtFj9PZ3EzjxvNGORAv7glWVK1rDUYWsFANu5fFoeOoL2MpsXOZQx2uiqhvS2M-dtBUDk20h4afXRxLPZvXz3rsxjYaq3nFHY-33tpDbN94I2fpt3xyEESI8kwNPpXGLCd0RH_tjJBdc1U1GCjKQT31vmfIGbNS0WZn6IF0BNqGtOFQ7o77l7AAd2hPmR13kD2KzUFgFQs3A_WPwEh6PXJEiw9PjtiPIodvYBKq-0DBuUnb-93di219pZue5Wy07JgIZxP_GXD2SzFlf8V5D2kJbXjvcBuOVuJ7xNutvYGcJszEveYX1nmGzRF-CVYnBbKb_grHxzjdoAZlIcKdUMVIFNn4wzDehwh7TMW3V6MnXFS1QD4yUloCwv_2yvp7ZlL3gGoQ0sFUJk8OxyqNdj8VcAhSyYzKF-2u5Gawciz4fWZUojo2D2Kn6iNZv5zN2_IdbO2p7ijtCX9QW=w1319-h989-no)
For this project, I wanted to make the entire thing from scratch, and this meant making the remote control as well. A friend of mine recently completed a [Nintendo Switch look-alike build](https://timee1994.weebly.com/nintimdo-rp.html) using a Raspberry Pi, and his design inspired me. I decided to make my controller with the same case and display so that I could have [wireless FPV](https://github.com/csteamengine/customQuadcopter/wiki/FPV-System) as well as a comfortable design that was intuitive, and stylish. It has definitely occurred to me that flying a quadcopter with a regular video game joystick may not be the best method, but that might be an issue I tackle with Heimdall Mark II. 

# Parts
_[Complete Parts List](https://docs.google.com/spreadsheets/d/1fytfGpR3bMobjHAzqJqzrq_ZJuHiureo6k2_p-OohWE/edit?usp=sharing)_
* [Arduino Nano](https://www.amazon.com/gp/product/B0713XK923/ref=oh_aui_detailpage_o03_s00?ie=UTF8&psc=1)
* [NRF24L01](https://www.amazon.com/gp/product/B06VSYJ7HN/ref=oh_aui_detailpage_o01_s00?ie=UTF8&psc=1)
* [10000mAh Rechargeable Battery](https://www.amazon.com/gp/product/B0194WDVHI/ref=oh_aui_detailpage_o02_s01?ie=UTF8&psc=1)
* [Offbrand Wii Controller](https://www.amazon.com/gp/product/B004JKZUJI/ref=oh_aui_detailpage_o03_s01?ie=UTF8&psc=1)
* [3D Printed Case](https://github.com/timlindquist/Nintimdo-RP_3D_models)
* [USB Wifi Module](https://www.amazon.com/gp/product/B06XC6T7KB/ref=oh_aui_detailpage_o06_s02?ie=UTF8&psc=1)
* [Raspberry Pi 2](https://www.amazon.com/Raspberry-Pi-Model-Desktop-Linux/dp/B00T2U7R7I/ref=sr_1_3?ie=UTF8&qid=1519057502&sr=8-3&keywords=rpi+2)
* [Momentary Pushbutton switches](https://www.amazon.com/gp/product/B075VBWFM6/ref=oh_aui_detailpage_o05_s00?ie=UTF8&psc=1)
* [Female Micro USB](https://www.amazon.com/gp/product/B0183KF7TM/ref=oh_aui_detailpage_o03_s01?ie=UTF8&psc=1)
* [Raspberry Pi Display](https://www.amazon.com/gp/product/B0153R2A9I/ref=oh_aui_detailpage_o02_s00?ie=UTF8&psc=1)
* [SMA Cable Extender](https://www.amazon.com/gp/product/B01DNMAEJS/ref=oh_aui_detailpage_o02_s00?ie=UTF8&psc=1)
* [RPi Fans](https://www.amazon.com/gp/product/B072FW3DDQ/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1)
* [RPi Heatsinks](https://www.amazon.com/gp/product/B01GE7Q060/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1)
* Hot Glue
* Perfboard
* Various wires and jumper cables
* Tactile Pushbuttons

# Steps
1. The first thing I did, was get my hands on a cheap off brand Wii controller that I didn't feel bad about tearing apart. I tore it apart and inspected all the wires and circuit boards to try and figure out how everything on there worked. I realized that it used conductive silicon buttons, which would be too hard to reuse in my controller, so I mostly ended up ditching those and only using the joysticks and button caps. 
2. Once I had the joysticks and button caps, I had a friend of mine 3d print the orange case for me, so that I could start mounting and testing buttons in it. 
3. Before I started testing buttons, I wanted to make sure that the radio modules would work, so I wired two NRF24L01 modules up to two Arduino Nano's, and wrote a test script to make sure that I could get them to communicate. I simply passed the string 'Hello World!' from one module to the other, and printed it out on the screen. The wiring schematic that I originally found had me using the pins on the side of the Arduino for the MISO, MOSI, and SCK pins, but I found that I could instead use the set of 6 ISCP pins on the end of the Nano for those purposes, this freed up 3 pins for use with buttons.   
4. I started by mounting the joysticks and soldering leads onto them for testing. I wrote a simple script to read the joysticks analog input on pins A0-A3, and print it out on the screen.
5. Once I finished reading the joystick input, I repeated the process for the rest of the buttons. To wire the buttons, all you need to do is wire one side of the button to ground, and the other side to a digital pin. In your code, set the pin mode to 'INPUT_PULLUP'. That way when the button is pushed, it will go from 1 to 0. So in your code, if the value is 0, the button is pushed.
5. Now that I had wired all the buttons up, and tested all of them, I wanted to make sure that I could transmit the data from one Arduino to the other, and use that data to control the drone. At this point, I customized the MultiWii flight controller software to support the NRF24L01, and I also added the custom struct I had created to store the input button data. MultiWii comes with a configuration software so you can view the live data that the Arduino is receiving on your computer monitor. I started the software and verified that the throttle, pitch, roll, and yaw were all being transmitted successfully. **I did find that when monitoring the input of ~10 buttons and trying to send radio signals, the Arduino did not have enough power and it would freeze. To fix this I just wired the radio module up to the Raspberry Pi's 3.3v output. Also, make sure that the ground of the radio module is connected to the Arduino and the Raspberry Pi, so they have a common reference point.**
6. Since the button input and radio transmission was working, the next thing to do was get the FPV system working with the two Raspberry Pi's. This part was incredibly easy, all I had to do was flash the EZ-Wifibroadcast image onto two different pi's and plug a camera into one of them. I then plugged the USB Wifi modules into each pi, and BOOM! I did go in and customize a few things about the FPV, but I will discuss that later.
7. Next, I used a schematic my friend Tim designed to power the controller with a switch. Since the switch would not be able to handle the current required, the schematic uses a PMOS Mosfet to power the system on and off. It was during this stage, that I tore apart the battery pack and placed the cells into the case. I wired the cells to the switch circuit as well as a female micro usb port so that I could recharge them. I was able to stuff everything into the case, but didn't have the USB's wired up.
8. I now had everything shoved into the case, but it was far from compact or organized. Not to mention, I hadn't wired any of the USB's up, so there was still work to do. I set about tearing the USB ports off of the pi, and once I got them off, I couldn't successfully wire a USB to the terminals no matter what I tried, so I assume I screwed something up during the disassembly. Finally, I tried wiring a USB extension cable up to the usb port and that worked like a charm. My guess it that the gauge of the wires I was using, was too thick, and the wires may have been too long. I'm still not sure what the issue was, but I have moved past it for now.
9. The final step, assuming I can get the USB's to work, is to mount the screen and connect it to the Pi. To do this, I used the extra 4 mounting holes on the display (size M3.0) to screw some perf board rectangles to act as locks. The locks rotate to pinch the display onto the case. I connected the displays power input to the Pi, and powered the Pi from the battery packs. 
10. Finally, I connected everything, and closed up the case to see if it worked as expected. To my surprise, everything seemed to be working perfectly! As an extra precaution, I wired the home button up to the Arduino's reset button, in case it decided to freeze during flight, I would be able to quickly reset it and get flying again. 

# Problems and Solutions
1. I ran into a problem where the Arduino would freeze when I pressed a button that was wired to pin 11 or higher, and I had no clue why. I found that the issue was caused by the radio module trying to consume more power than the Arduino could reliably supply while it was monitoring all those buttons, so the Arduino would freeze. The solution was to power the radio module from the Raspberry Pi's 3.3v output and connect the ground to both the Pi and the Arduino, so they have a common reference point.

2. I couldn't get the switch circuit to work with the PMOS Transistor, and I figured out that I incorrectly assumed the tabs on the end of a perf board go all the way through to the other side. The solution was to not assume that, and to directly connect the wires to the transistors gate, source and drain.

3. I removed the USB's and Ethernet jack from the pi, and I could not for the life of me get new female usb jacks wired up that the pi would recognize. I never actually found a solution to this problem, but I did get past it by cutting a usb extension cord and wiring it to the usb pins on the pi. I don't know why this worked and a regular female jack did not, but oh well. I will look into it again if I get a chance.

4. There were times in this process that the Arduino would stop sending data through serial or through radio, and I found that every single time, the issue was caused by a solder breaking, and a wire just floating there. This was easily fixed by soldering the wire back down. A more permanent solution to this problem would be to hot glue on top of the soldered parts, but I avoided that at first, in case I needed to rewire stuff. 

5. Once I had everything installed and working, I found that the controller would overheat and lose the ability to display the video after about 10 minutes. To counteract this, I installed a small fan that was powered by the 5v and gnd pins of one of the usb slots. This extended the window that I was able to view the video drastically, as I have yet to see it overheat.

6. I found that with the battery connected to the Pi, and the Arduino drawing power from the Pi's USB slot, that the Arduino would periodically lose power and fail to send the radio signals. This would be bad, as it would freeze on the last value sent to the drone. If the throttle was high, then it would remain high for several seconds until the Arduino woke back up. To fix this, I provided the Arduino with a direct 5v from the battery. This problem has not occurred since.

7. I have noticed as I continuously screw and unscrew the standoffs that hold the top and bottom pieces of the case together, that the hot glue does not hold very well. I can't tighten the case up too much, or the standoff pull straight out of their mounts. To fix this, I will have to redesign the case, or replace the hot glue with something much stronger.

8. Occasionally, the USB wifi stick fails to register with the Pi, and the video stream is not able to display. The only fix I have found for this, is unplugging the wifi card, plugging it back in, and restarting the controller. It may take several rounds of this to get it to register but it has always seemed to come back. Will continue searching for the permanent fix.

# Next Steps
Here are some future goals I have for the controller.
* Ability to capture pictures from the drone
* Use QTRPi to add some touchscreen functionality to the display
* Plug a USB drive into the controller and it automatically transfers any images or videos saved in the cache.
* Receive and display and telemetry data from the drone

TODO: Create and add wiring diagram

# Case
The case was printed by a friend of mine, using the Prusa i3 mk2s 3d printer. The case was designed by another friend of mine for his [Nintimdo RP Project](https://timee1994.weebly.com/nintimdo-rp.html). Files for the 3d models can be found on his site. The case was printed in 4 parts due to size limitations of the Prusa, but if you have a large print bed, there are complete files for printing the case in only 2 pieces.

After printing the case, I attached the quarter sections using standard metal dowel pins, and super glue. The bottom half has a mount for a standoff and screw to pull the quarters together. Once I had the top half and the bottom half assembled, I glued the standoffs onto the top half so it could be screwed to the bottom half. I actually printed and assembled the case fairly early in the process so I had something to mount all the buttons onto for testing. Ideally, I would have had my own printer so that I could make the case customized for my needs, but sadly that is not the case.

# Images 
[https://photos.app.goo.gl/wnndPZ4EGaG6mMqA3](https://photos.app.goo.gl/wnndPZ4EGaG6mMqA3)