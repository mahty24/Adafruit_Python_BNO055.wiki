# Introduction
Team Members: Mahatem Moges, Wayne Stevens, Nnaemeka Igwe, Chidike Iromuanya
 
Welcome to the Remote Driving with Adafruit BNO055 IMU Wiki! In this page, you will learn the components we used for this project and the steps needed to recreate the result. Our team of engineers decided to create a robot that can be controlled by data from an Adafruit BNO055 IMU via two Raspberry Pi Zeros.

# Components list
* Two Raspberry Pi Zeros
* Two LiPo 1000mAh/7.4V batteries
* Two Shadow Robot Chassis and wheel assembly kits
* Raspberry Pi Camera
* Raspberry Pi Camera mount
* Raspberry Pi LCD screen
* External Power supply
* Servo Motor for camera
* Three on-board breadboard
* Adafruit BNO055 IMU

The battery packs are essential for supplying power to the Raspberry Pi, motors for the wheels, and Servo for the camera. The Raspberry Pi will power the camera. The camera needs to be mounted for stability, and we rigged it to a plastic fitting. Zip ties are the best mechanisms for tying together the two chassis in order to create a 4-wheeled robot.

# Assembling the Robot 
To build the robot, we used this video from SparkFun's YouTube channel as guidance for chassis assembly:

[![Robot Chassis Assembly](https://img.youtube.com/vi/aJRYTqZu5OE/0.jpg)](https://www.youtube.com/watch?v=aJRYTqZu5OE "SparkFun - Shadow Chassis Assembly Guide
")

Our robot uses a combination of two Shadow Robot chassis to create a 4-wheeled robot. To connect the two frames, we used a mix of zip-ties and tape across overlapping areas of the base.

# Running the Code
[Code for Running Project](../blob/master/server/main.c)

# Future Works
