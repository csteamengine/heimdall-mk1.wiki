# Drone
I have not had time to design the frame of the quadcopter yet, and as I don't have a 3D printer, I will likely just buy one for this version. I eventually plan to design a custom frame and print it myself, but other more important purchases must come first. I will eventually want to add a nicer camera, and improve upon the range of the system by integrating better WiFi cards.

# Flight Controller
For the flight control software, I am using a modified version of the MultiWii Arduino program. I modified it so that I could send custom commands through the radio modules, as well as output commands through the serial port which was connected to the Raspberry Pi FPV system. Some examples of custom commands I might want to send would be to take a snapshot, or pivot the camera up or down. As the camera would be connected to the Pi, I would need to send radio commands from the controller to the drone's Arduino, which would then send the command to the pi. 

# Parts
[Full Parts List](https://docs.google.com/spreadsheets/d/190-H1HVt6vPPjZyW5QLHynLBkHEoMEI3d-EJzegHPew/edit?usp=sharing)

# Images
[Images](https://photos.app.goo.gl/ATi1PnPaWswd6bAB3)

# Steps
1. Since I had never used most of these modules before, this part of the project was definitely driven by the guess and check method. I started by hooking up the radio module to make sure that I would be able to wirelessly communicate between the remote and the drone at all. I started by experimenting with different setups, data packets and tunnels to see what would work best. I ended up creating a struct that could store all the data I needed. The remote then reads in all the control inputs, stores them in the struct object, and sends them to the drone. 
2. I then modified the MultiWii flight control code to handle the NRF24L01 module, as well as the new struct that I created. Upon receiving a package, the struct is read and the throttle, roll, pitch, yaw and other button values are sent to the PID algorithm. 
3. Since MultiWii has a GUI that allows you to view the different inputs, outputs, and values that are set for the drone, I used that to gradually add on different modules. I started by putting the Arduino nano on a large breadboard and gradually adding new modules one at a time. 
4. The first module I added was the MPU6050 accelerometer. This module needs to be connected to the 5v pin, the digital pin 2 (to act as an interrupt) and the A4 and A5 pins for clock and data. I will mention early on, that multiple devices require those analog pins, but that is not a problem because the I2C protocol can handle multiple devices on the same pins as long as they have different addresses. Which in this case is not a problem. Once I had the MPU6050 plugged in, I hooked up the Arduino to my computer to make sure it was working with MultiWii. To test with MultiWii, you just need to connect your Arduino to your computer, then open up the GUI and select the correct port. Once selected, click `Start` to see real time input data.
5. Once I got the gyro working, I moved on to the barometer which is the BMP180 module. The setup here was similar to the MPU6050, except that this module requires 3.3v. As I mentioned before, this module needs to be wired to the A4 and A5 pins as well, so the solution here, is to simply plug them into those pins along with the MPU6050. The code can correctly pull information from both devices as long as they are different addresses (which they are). I tested this in the MultiWii GUI by holding the breadboard and lifting it above my head and then down to the floor.
6. The last module I needed to connect was the HMC5883L Compass. This module followed the same pattern as the previous two modules. It needs 5v and the two analog pins previously mentioned. Testing this module was as simple as before, but instead of lifting it and lowering it, I made sure when stationary, the readings didn't rotate (yaw) at all, and when I twisted the breadboard, the GUI showed the graphical drone model spinning correctly. 
6. Once I had tested all the modules and found them all to work together, I wired all the motors up to the Arduino, and did a full dress rehearsal. The next step was to calibrate the ESC's. To do this, I uncommented the line in the config.txt file that reads something like `CALIB_ESC_CANNOT_FLY`. After uploading this code to the Arduino, and plugging the LiPo battery into the motor power distribution board, the Arduino will calibrate the ESC's according to your min and max throttle settings (also found it config.txt). Once the calibration is complete, comment that line again, and upload the code to the Arduino. Next, I started up my custom remote control, plugged the LiPo battery into the motor power distribution board, and plugged the Arduino into the computer so I could view the data on the MultiWii GUI. 
7. Since everything appeared to be working correctly, it was time to make the circuit a little more permanent. For now, I created a schematic to help myself with the soldering part, but in the future I will print out a PCB for the Arduino and all the sensors to mount onto. Pictures of the circuit I made can be found in the Google Photos album. Basically, all I did, was create a hat for the Raspberry Pi, so that I could mount the 'Flight Controller' I had created onto it. I then soldered all the modules into place and added screw terminals to wire the power source and motor leads to. I tested along the way to make sure I hadn't fried any components, and if I had, then I could replace them right away. 
8. Next, since the LiPo outputs 11.1v and the Pi needs a very steady 5v, I needed to find a way to power the Pi and the Arduino all from the same battery source. This part took some clever thinking, and I am rather proud of my solution. I had an old car usb charger that I no longer needed, I know that car batteries are 12v and I new that the charger output 5v. I tore the car charger apart, and soldered the 11.1v output onto the chargers input, then I connected the Pi to the usb plug at the other end of the charger. BOOM! 5v to the Pi, and no custom circuitry needed!
9. Since the Arduino vin can handle 12v, I didn't need to modulate the power from the battery. I simply connected to leads from the power board to the vin and gnd on the Arduino and voilà! To make the connection more secure, I added another screw terminal set onto the circuit I had created, and wired that to the Arduino. Then I could screw the power wires in and remove them if adjustments were needed. 
9. Once the circuit was complete and functioning, I started to assemble the rest of the drone frame and install the different components onto it. The center compartment holds the Pi with the custom circuit mounted on top of it, while the power distribution board hangs underneath the drone. On the power distribution board, rests the 5v converter stolen from a car charger, and the LiPo battery mounts on top of the drone. The battery connects to the power board, which outputs power to all 4 motors, the DIY 5v regulator, and the Arduino. 

# Features
The drone has several features that either come built in, were added by me, or were added when the extra modules were added. 
## Arm/Disarm
This one is particularly useful, as I can plug the battery into the motors without worrying about losing fingers. When the system gets reset or power cycled, it defaults into an unarmed state. The motors will not spin or react to any throttle input whatsoever. To arm the motors, I simply have to hold the throttle all the way down, and push the roll joystick all the way to the right. The motors will start spinning at min throttle until I start raising it. Similarly, to disarm the motors, I hold the throttle all the way down, and push the roll joystick all the way to the left. The motors will shut off and I can safely approach the drone to shut it off or pick it up.

## Altitude Hold/Yaw Hold
With the BMP180 barometer module and the HMC5883L compass module, the drone has the ability to hold its altitude and yaw if the throttle/yaw is not telling it to do otherwise. This could be useful if I were using the drone to film something and I wanted it to remain steady in its position. On the other hand, I don't have a GPS module on board, so the drone will likely drift around on the X/Y plane, but at least it wont spin or change altitude. 


# Future Goals
* Extendable/retractable landing gear
* Pivotable Camera Mount
* Frame Mounted LED Animations
* Fold in wings for more compact transportation
* Custom designed case that is buoyant and water resistant to protect the electronics inside.
 

TODO: Create and add wiring diagram

# Price Breakdown

# Images 