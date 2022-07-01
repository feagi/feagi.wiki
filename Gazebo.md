Embodiment is essential to testing the functionality of brain circuitry, whether artificial or not. FEAGI provides users the option of using a physical or simulated embodiment. This page will focus on the simulated embodiment. 

# Introduction to Gazebo 
## Simulation Environment Features
FEAGI currently supports integration with [Gazebo](https://gazebosim.org/home), which is 3D robotics simulator.
Features of Gazebo:
* Supports user interaction with the environment and objects within the environment.
* User can add and manipulate objects within the simulated environment 
* Integration with [ROS](https://www.ros.org) to help create custom robot applications


## How to interact with Gazebo
For those who are unfamiliar navigating in gazebo, here are the most important controls. 
* Scroll up: zoom in and zoom out
* click and drag: move view left forward and backward
* shift click and grad: rotate
* Have the camera to follow the robot: Right click on the robot and select follow
* To move the robot select this icon. and drag the arrows in the x,y,z planes
* To rotate the robot select this icon. drag the line in the x,y,z plane


** link to video in neuravault that displays gazebo's controls **

## Default settings in FEAGI
All of the settings in gazebo regarding the type, weight, size, location, sensors of the robot can all be changed. Currently, these defaults are not parameterized, but will be soon. To change these variables to fit individual needs, please refer to the [developer guide](https://github.com/feagi/feagi/wiki/Creating-a-Simulation-with-ROS2-and-Gazebo) for more information.  
**Current Presets**
* The selected map of the environment gets automatically reloaded when the robot leaves the boundaries
* The endplate containing the three IR sensors is extended slightly in front of the robot.
* There are no walls in our environment so the robot can move forever

# Advanced Gazebo Information: 
In order to create custom simulations with ROS2 and Gazebo please refer to [this](https://github.com/feagi/feagi/wiki/Creating-a-Simulation-with-ROS2-and-Gazebo) page under the developer's guide for more information.


