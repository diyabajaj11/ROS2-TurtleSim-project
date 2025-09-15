# ROS2 TurtleSim Controller 

A simple ROS2 project to control the TurtleSim simulator.
This node moves the turtle along a square path and demonstrates how to use ROS2 topics and services in Python.

## Features
Publishes velocity commands to /turtle1/cmd_vel to draw a square.
Uses the /clear service to reset the background.
Written in Python as a ROS2 node.
Lightweight example for learning ROS2 publishers, subscribers, and services.

## Requirements
ROS2 (tested on Humble)
turtlesim package

## Build and source:
cd ~/ros2_ws
colcon build
source install/setup.bash

## Start TurtleSim in one terminal:
ros2 run turtlesim turtlesim_node

## Run your controller in another:
ros2 run turtlesim_controller square_drawer

You’ll see the turtle draws a square, then clear the screen!
