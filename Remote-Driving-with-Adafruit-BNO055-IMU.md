# Introduction
Team Members: Mahetem Moges, Wayne Stevens, Nnaemeka Igwe, Chidike Iromuanya
 
Welcome to the Remote Driving with Adafruit BNO055 IMU Wiki! On this page, you will learn the components we used for this project and the steps needed to recreate the results. Our team of engineers decided to create a robot that can be guided by data from an Adafruit BNO055 IMU, with the help of two Raspberry Pi Zeros. One Pi, located on a controller, will receive positional data from a connected IMU and send it to a client server. The client server then reads the IMU data and does the calculations necessary to provide the appropriate PWM signal to the motors of wheels of the robot. The Pi on the robot will then receive the PWM data and provide the exact power to be supplied to each motor, relative to the motion of the controller. A Raspberry Pi camera mounted on the robot will also provide a livestream of the robot's path so that a driver can control the robot without seeing it directly. Data from the IMU and the camera will be sent using socket communication over WiFi. 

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


The battery packs are essential for supplying power to the Raspberry Pi and the motors for the wheels. The Raspberry Pi will power the camera. The camera needs to be mounted for stability, so we rigged it to a custom plastic fitting. Zip ties were the best mechanisms for tying together the two chassis in order to create a 4-wheeled robot. The zip ties are also useful for keeping battery sources rigid to the frame of the robot.

# Assembling the Robot 
To build the robot, we used this video from SparkFun's YouTube channel as guidance for chassis assembly:

[![Robot Chassis Assembly](https://img.youtube.com/vi/aJRYTqZu5OE/0.jpg)](https://www.youtube.com/watch?v=aJRYTqZu5OE "SparkFun - Shadow Chassis Assembly Guide
")

Our robot uses a combination of two Shadow Robot chassis to create a 4-wheeled robot. To connect the two frames, we used a mix of zip-ties and tape across overlapping areas of the base.

# Running the Code
In order to create an efficient system for data transfer, we set up a client server written in Python that received IMU data from the controller. The client code then uses the IMU data to calculate how much power will be driven to each motor, determining the direction of motion for the robot. The Pi on-board the robot receives PWM values from the client server and provides those values directly to the motors. 
The client code can be found here:
[Client Server Code](../blob/master/server/main.c)

The Robot code can be found here: 
[Robot Code](../blob/master/server/main.c)

In order to setup the IMU with the Raspberry Pi Zero, we used this webpage for guidance: 
https://learn.adafruit.com/bno055-absolute-orientation-sensor-with-raspberry-pi-and-beaglebone-black/overview

* //Link for setting up RPi camera


# Finished Product
//Link to YouTube video of final demo
