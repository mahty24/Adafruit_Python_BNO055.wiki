# Introduction
Team Members: Mahetem Moges, Wayne Stevens, Nnaemeka Igwe, Chidike Iromuanya
 
Welcome to the Remote Driving with Adafruit BNO055 IMU Wiki! On this page, you will learn the components we used for this project and the steps needed to recreate the result. Our team of engineers decided to create a robot that can be guided by data from an Adafruit BNO055 IMU, with the help of two Raspberry Pi Zeros. One Pi, located on the controller, will receive IMU data and send it to the other Pi. The on-board Pi will receive that data and compute how much power is to be supplied to each motor in order to replicate the motion of the controller. Data from the IMU and the camera will be sent using socket communication over WiFi. 

# Components List
* Two Raspberry Pi Zeros
* Two LiPo 1000mAh/7.4V batteries
* Two Shadow Robot Chassis and wheel assembly kits
* Adafruit BNO055 IMU
* Three on-board breadboards
* Raspberry Pi Camera
* Raspberry Pi Camera mount
* Servo Motor for camera
* Raspberry Pi LCD screen
* Breadboard to mount IMU and LCD screen
* External Power supply


The battery packs are essential for supplying power to the Raspberry Pi, motors for the wheels, and Servo for the camera. The Raspberry Pi will power the camera. The camera needs to be mounted for stability, and we rigged it to a custom plastic fitting. Zip ties are the best mechanisms for tying together the two chassis in order to create a 4-wheeled robot.

# Assembling the Robot 
To build the robot, we used this video from SparkFun's YouTube channel as guidance for chassis assembly:

[![Robot Chassis Assembly](https://img.youtube.com/vi/aJRYTqZu5OE/0.jpg)](https://www.youtube.com/watch?v=aJRYTqZu5OE "SparkFun - Shadow Chassis Assembly Guide
")

Our robot uses a combination of two Shadow Robot chassis to create a 4-wheeled robot. To connect the two frames, we used a mix of zip-ties and tape across overlapping areas of the base.

# Running the Code
[Main Code for Running Project](../blob/master/server/main.c)
* //How to setup client/server
* //Link to page and steps for setting up IMU for RPiZero and RPi3
* //Link for setting up RPi camera


# Finished Product
//Link to YouTube video of final demo
