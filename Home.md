Welcome to the SmartCar wiki!
# Smart Car Based on ROS
This project aims to build a ROS car and provides a platform for me to study ROS better and understand the basics of Robotics.

## Overview:
- Remote control

## Remote control
This is the first step of my ROS car. I try to give my car the remote control ability and set up the framework of the SmartCar project. Remote control will enable people to use a Xbox wireless controller to move the car.
Similar job has been done in one of my repositories [ros_learning_joy](https://github.com/0aqz0/ros_learning_joy).
But it's written in C++. And I want to build this project in Python.

The test version of remote control function is accomplished by three nodes: joy_receiver, joy_node, turtlesim_node.

To run the test:

> roslaunch smart_car turtle_joy_test.launch

Then you can move the turtle with the joystick:

![photo](https://wx4.sinaimg.cn/mw690/007jahDFly1fv70exmpx0j30ds0f8gls.jpg)

This is just a simple test to figure out if the joystick is configured correctly.

My goal is to use the Xbox One wireless controller to control the car.

In order to achieve this, I wrote a node named actuator_motor. This node can receive the message from the joy_node and control 4 motors to move around.

