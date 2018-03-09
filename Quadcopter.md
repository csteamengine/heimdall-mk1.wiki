# Quadcopter
I have not had time to design the frame of the quadcopter yet, and as I don't have a 3D printer, I will likely just buy one for this version. I eventually plan to design a custom frame and print it myself, but other more important purchases must come first. I will eventually want to add a nicer camera, and improve upon the range of the system by integrating better wiFi cards.

# Flight Controller
For the flight control software, I am using a modified version of the MultiWii Arduino program. I modified it so that I could send custom commands through the radio modules, as well as output commands through the serial port which was connected to the Raspberry Pi FPV system. Some examples of custom commands I might want to send would be to take a snapshot, or pivot the camera up or down. As the camera would be connected to the Pi, I would need to send radio commands from the controller to the drone's Arduino, which would then send the command to the pi. 

# Parts
[Full Parts List](https://docs.google.com/spreadsheets/d/190-H1HVt6vPPjZyW5QLHynLBkHEoMEI3d-EJzegHPew/edit?usp=sharing)

# Steps
Since this project requires a lot of pins on the Arduino to be used, I needed to free up some space, so the first step was to solder the ISCP pins onto the Arduino to be used to control the radio module. This right off the bat freed up 5 pins, which I could now use for controlling ESC's, servos, or any other peripherals I wanted. The wiring diagram for the flight controller can be found below. I will update it as I make changes to it, or if I add another peripheral.

# Future Goals
* Extendable/retractable landing gear
* Pivotable Camera Mount
* Frame Mounted LED Animations
* Fold in wings for more compact transportation
* Custom designed case that is buoyant and water resistant to protect the electronics inside.
 

TODO: Create and add wiring diagram

# Price Breakdown

# Images 