# Heimdall Mark I
This project started many years ago when I first got into programming, at a competition called HackISU. My friend and I attempted to make a Raspberry Pi quadcopter that was controlled through bluetooth by a PS3 controller. We were new to programming, so we didn't implement a PID algorithm or even use a gyroscope to keep the copter level, so needless to say, it ended poorly. That was years ago, and since then I have gained enough experience to take another crack at it.

# Goal
My goal for this version, was to not only construct the quadcopter from scratch, but the remote controller as well. I wanted the quadcopter to be controlled with radio signals, and to also have a camera attached to broadcast real-time video. Also, I wanted the controller to be able to send those radio signals to the quadcopter, as well as receive the video stream and display it on a built in 7 inch screen.

# [Quadcopter](https://github.com/csteamengine/heimdall-mk1/wiki/Quadcopter)
For the quad, I decided to use an Arduino to act as the flight controller, that was connected to an NRF24L01 radio module to receive commands from the remote. I used an MPU6050 gyroscope to track yaw, pitch and roll, which was fed into a modified MultiWii flight control Arduino program. I modified the MultiWii program to use my custom radio commands being sent from the controller. MultiWii uses a PID algorithm to ensure the drone smoothly adjusts its orientation. Once each motors thrust had been calculated, the Arduino would tell the ESC's what to set each motor to.

# [Remote Control](https://github.com/csteamengine/heimdall-mk1/wiki/Remote-Control)
The remote for this project was the part that I really wanted to get right. I wanted it to be similar to a Wii U or a Nintendo Switch, where it would have a nice big, built in touchscreen display to view the real-time flight video. The actual controls were handled by an Arduino which was connected to the same NRF24L01 radio module as the drone to ensure compatibility. I stole the buttons and joysticks out of a cheap off-brand wii controller to get a nice look and feel out of the controls. 

# [FPV](https://github.com/csteamengine/heimdall-mk1/wiki/FPV-System)
For the FPV system on this drone, I used the EZ-Wifibroadcast Raspberry Pi image along with the RPi camera and official display. EZ-Wifibroadcast uses USB wifi modules to transmit the video signals from one Pi to another Pi. The Pi with the camera is automatically configured to transmit, while the other Pi automatically receives and displays the video. There is some latency in this type of system, but that is not something I was too worried about. In the end, the drone broadcast the video over wifi to the controller which displayed it on the built in 7 inch display.

# Finished product
# Review