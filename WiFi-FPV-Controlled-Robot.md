# Introduction
Team Members: Mahetem Moges, Wayne Stevens, Nnaemeka Igwe, Chidike Iromuanya

[[https://github.com/mahty24/Adafruit_Python_BNO055/blob/master/IMG_4282-2.jpg]]

Welcome to the WiFi FPV Controlled Robot Wiki! On this page, you will learn the components we used for this project and the steps needed to recreate the results. Our team of engineers decided to create a car robot that can be guided by data from an Adafruit BNO055 IMU, with the help of two Raspberry Pi Zeros. One Pi, located with a driver, will receive angle data from a connected IMU and send a command to the Pi on the robot. The Pi on the robot then finds these command from the data received and send them to an H-bridge that controls the robot motors. A Raspberry Pi camera mounted on the robot will also provide a live stream of the robot's path so that a driver can control the robot without seeing it directly. Data from the IMU and the camera will be sent using WiFi. 

# Components List
* Two Raspberry Pi Zeros
* Two LiPo 1000mAh/7.4V batteries
* Two external Power supply blocks (5V)
* Two Shadow Robot Chassis and wheel assembly kits
* Four Hobby Gearmotor 140 RPM DC motors
* Zip ties
* Adafruit BNO055 IMU
* Three small breadboards
* Raspberry Pi Camera
* Raspberry Pi Camera mount
* Long Breadboard to mount IMU and power block
* One H-bridge motor driver from Sparkfun


The battery packs are essential for supplying power to the Raspberry Pi and the motors for the wheels. The Raspberry Pi will power the camera. The camera needs to be mounted for stability, so we rigged it to a custom plastic fitting. Zip ties were the best mechanisms for tying together the two chassis in order to create a 4-wheeled robot. The zip ties are also useful for keeping battery sources rigid to the frame of the robot.

# Assembling the Robot 
To build the robot, we used this video from SparkFun's YouTube channel as guidance for chassis assembly:

[![Robot Chassis Assembly](https://img.youtube.com/vi/aJRYTqZu5OE/0.jpg)](https://www.youtube.com/watch?v=aJRYTqZu5OE "SparkFun - Shadow Chassis Assembly Guide
")

Our robot uses a combination of two Shadow Robot chassis to create a 4-wheeled robot. To connect the two frames, we used a mix of zip-ties and tape across overlapping areas of the base. 

The four DC hub motors receive power outputs from the TB6612FNG Motor Driver H-Bridge circuit connected to the raspberry pi. There are two PWM outputs coming from the pi, one of those output signals controls two motors on the left side of the vehicle while the other PWM signal controls two motors on the right side of the vehicle. The two 7.4 V LiPo cells are connected in series to provide approximately 15.2 V to the motors. This configuration allows for efficient movement and turning. [Here](https://learn.sparkfun.com/tutorials/tb6612fng-hookup-guide#board-overview) is the link with pin description for the Sparkfun Motor Driver. We followed those descriptions and connected the standby pin to a 3.3V pin from the Pi to make the driver functional. If the standby pin is not connected to a 3.3 V source, the robot will not move.

To aid the setting up of the Raspberry Pi camera stream, we used the below webpage, directly from the RPi website, to configure the camera. This page along with the embedded video will guide you in streaming the video from one computer to another.

[This](https://www.raspberrypi.org/documentation/usage/camera/raspicam/raspivid.md) is the link for the instruction to set up the raspberry pi camera, and below is a YouTube video showing how to set up and run the Pi camera.

[![Streaming Raspberry Pi Video from One Computer to Another](https://img.youtube.com/vi/JjPsW-7FUng/0.jpg)](https://www.youtube.com/watch?v=JjPsW-7FUng "Raspberry Pi camera module streaming video to another computer
")
# The Code

## Explanation
In order to create an efficient system for data transfer over WiFi, we set up a client-server socket communication. Since the IMU library is written in Python, we set up one side of the communication using Python. We set up the client side with Python and the server side with C++. The client can be written in C++ and server in Python. There was no reason for our choice. The client code reads angle data from the IMU and calculates a two PWM signal: one for the left side and another for the right side of the robot wheels. These signals are sent over WiFi to the server. The server parses through the data it receives for the PWM values. It then passes these PWM signals to the designated pins. 
The client and the server code can be found here: [Client Server Code](../blob/master/server/main.c) and 
[Robot Code](../blob/master/server/main.c).

## IMU Setup
In order to set up the IMU with the Raspberry Pi Zero, we used the following webpage for guidance. [BNO055
IMU wiring](https://learn.adafruit.com/bno055-absolute-orientation-sensor-with-raspberry-pi-and-beaglebone-black/hardware). You only need to follow the wiring instruction found on the page. When you get to the instruction to disable the kernel serial port, come to the instruction below.

1. run `sudo raspi-config' on a terminal
2. go to interfaces and serial
3. click `no` for the first prompt and `yes` for the second and reboot the Pi

## Running The Code
For both sides of the Raspberry Pi, log in to the Pis and download the GitHub repository at [Adafruit_Python_BNO055](https://github.com/mahty24/Adafruit_Python_BNO055).
For the server side, first, compile the C++ code in the server folder. Using terminal go to the directory of the server folder and run the executable file using the command `sudo ./[NAME OF THE EXECUTABLE FILE]`. It will jump to the second line and stop. It will not do anything until it connects to the client.

On the client side, go to the directory of the client code and run the code using `sudo python client.py`. It will start displaying angle values and confirmation messages received from the server. You can tilt the IMU forward and backward to move the robot forward and backward respectively. Tilting to the right and the left will turn the robot likewise. 

# Final Demo
Below is a YouTube video showing the final robot demo.

[![WiFi FPV Controlled Robot](https://img.youtube.com/vi/6HYgkulTdMA/0.jpg)](https://www.youtube.com/watch?v=6HYgkulTdMA "WiFi FPV Controlled Robot
")