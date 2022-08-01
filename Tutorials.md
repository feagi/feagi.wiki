These tutorials are intended to provide an introduction to some of the most important features in FEAGI. All tutorials assume you have already cloned the GitHub repository. If you haven't done that yet, please follow [these](https://github.com/feagi/feagi/wiki/Deployment-(for-the-public)) instructions.

# Tutorial 1: Getting started with FEAGI
This tutorial will detail everything needed to get feagi up and running. First we will review launching the gui, how to load a genome onto a virtual robot, and review some of the terminology used across the platform and throughout the documentation. VIDEO COMING SOON
## Launching the GUI
1. If you haven't yet cloned and built the feagi repository, please follow the instructions listed in the [Deployment Guide](https://github.com/feagi/feagi/wiki/Deployment)
2. In the command line, navigate to the feagi folder on your local device.
3. Change the directory to the docker folder by executing the command ```cd docker```
4. Create an instance of the application by running the command
``` docker compose -f feagi.yml up -d ```
5. Open a browser and navigate to http://localhost:3000/
6. After a few seconds, the GUI will appear 

<img src="https://user-images.githubusercontent.com/52722031/176264757-183931e2-7e31-4e6f-8611-ec4a4c4d4c2e.png"  width=50% height=50%>


## Loading a genome
1. For this tutorial, select the virtual robot option. You will arrive on a page that looks like this
<img src="https://user-images.githubusercontent.com/52722031/176265882-264a48ce-5299-49ce-99dd-2f046dcf3389.png"  width=50% height=50%>

![image](https://user-images.githubusercontent.com/26581495/182188768-fc09bb91-d32f-43f7-8331-5da1d22b7308.png)



2. Select the default genomes option to choose from a list of preset genomes. You will then arrive on a page that looks like this. 
<img src="https://user-images.githubusercontent.com/52722031/176266487-aa9df1eb-aea9-4c7a-a83a-668ad7dd4d9b.png"  width=50% height=50%>   

3. Select the default genome.
4. You will be directed to the monitoring page where two main panels will be displayed. On the left hand side is an [interactive visualization]() of the artificial brain. On the right is the [simulation environment]().

![Screen Shot 2022-07-11 at 4 09 31 PM](https://user-images.githubusercontent.com/52722031/178349613-9b91ed37-bd64-40fe-b6f9-c4d45dc01195.png)

## Interacting with the artificial brain and the simulation environment
First checkout our pages on the [brain visualization]() and the [environment simulation]() to learn more about navigating and interacting with the panels.

### Connecting Sensory Input and Motor Output
As soon as you load the default genome, you will see the car begin to move. This genome uses data collected from the infrared sensors to control the motors of the robot. If a sensor detects that the car is on a dark surface, a corresponding voxel in the detect_dark (also known as the [IR IPU](https://github.com/feagi/feagi/wiki/Special-Cortical-Areas#infrared-ipu)) cortical area will become active. When one of the voxels in the detect dark cortical area becomes active, which is indicated by a red color. The active voxels in the detect_dark area then activate the move forward cortical area, which activates the motor_OPU, which controls the output of the motors. Additionally, if a robot's sensor detects it is on a bright surface, the corresponding voxel in the detect_bright cortical area (also known as the Inverse IR IPU) will become active. When active, these voxels will then activate the rotate cortical area, which activates a combination of motors that cause the robot to rotate. This simple circuit demonstrates the capacity to use sensory input to guide motor output.

### Resetting the Robot
In order to demonstrate the simplest way to interact with the brain, we will use the cortical area called reset. This is a special cortical area that when activated, will put the robot back to its initial starting position. 
1. Click on the cortical area name reset. The cortical area will be green. 
2. Press the space bar. When the space bar is pressed any green voxels will become active and turn red. You should then see the robot return to its initial starting position on the map.

### Monitoring Membrane potentials

### Loading a different genome






# COMING SOON




* Navigating 
* Interacting with the voxels
* clicking on a voxel
* Stimulating a voxel

2. Gazebo
* Navigating
* Moving the robot
* demonstration of moving the robot on and off the whitespace and observing the changes in the IR data.

3. Interacting with the brain via stimulation
* click on the start cortical area to start the simulation
* click on the stop cortical area to stop the simulation
* click on the init cortical area to move the robot 






**The remainder of the tutorial is coming next week.**
* navigating godot and gazebo (link to the Godot and gazebo pages
* Introduction to the components of the environment -- the two panels, the API docs, cortical areas, voxels, etc.
* How to stimulate a voxel
* What am I looking at? 

The genome you just loaded is called the investigate genome. The purpose of this genome is to demonstrate a simple example of how our platform can integrate sensory information to influence motor actions. In this case, the smart car has three infrared sensors on the endplate. The IR IPU detects whether the car is on a bright surface or a dark surface. When a voxel in the IR IPU is illuminated, that sensor is detecting a dark surface. The inverse IR IPU is the exact opposite of the IR IPU. The voxels in the Inverse Infrared IPU become active when the sensor is detecting a bright surface. If any of the voxels in the IR IPU are active, the robot will move forward, because the IR IPU is connected to the forward cortical area. If all of the voxels in the inverse IR IU are active (meaning none of the voxels in the IR IPU are active) the car will rotate. The rotate and forward cortical areas synapse on the motor OPU to control the combination and extent of motor activation.

The brain simulation component of FEAGI is an interactive representation of the brain. The most important interaction is via stimulation. When you click on a voxel and then press the space bar, you are activating that voxel. To demonstrate this capability, we will use the reset IPU. When the reset IPU is activated, it returns the robot to it initial starting location in the environment. First click on the reset IPU voxel. This voxel will now appear green. When you press the space bar, any voxels highlighted in green will be activated. It is possible to stimulate multiple voxels at a time. To deselect all active voxels, press fn-delete.



2. To stimulate a voxel within a cortical area, click on a the voxel. This voxel should now appear green. Any green voxels will be stimulated when the space bar is pressed. To deselect all of the voxels, press the fn-del keys at the same time. 
  * What is a voxel? Each cortical area consists of one or more voxels. Inside each voxel, there are one or more neurons. For the purposes of this tutorial, each voxel will only have one neuron. 
  * What is inside a voxel? 
  * How are voxels connected? 



 
3. Here is some terminology that will be consistently used in the platform:
* Each named group is considered a cortical area. A cortical area consists of one or more voxels.
* voxels can be connected to each other in different ways. To learn more about the connectivity patterns [click here](INSERT LINK). 
* A voxels can be one of three colors each with a different meaning
  * Red: This means the voxel is active on a particular burst
  * Grey: This means a voxel is not active on a particular burst
  * Green: If the space bar is pressed, any of the green voxels will become activated

In our system there are Input Processing Units (IPUs) and Output Processing Units (OPUs). These processing units are the interface between the artificial brain and the simulated or physical environment. To learn more about all of the currently supported IPUs and OPUs, click here (INSERT LINK). In the default genome for this tutorial you can see multiple IPUs and OPUs as follows:
  * Infrared IPU - converts data from infrared sensors on the physical robot into a cortical structure
  * Motor OPU - converts cortical activation into commands that control the motors of the robot

# Learned Line Tracking
1. Upload the conditioned_avoidance_2.py genome in the smart car repository using the GUI
2. Wait for gazebo and Godot to load
3. Use the Postman collection and execute the 1. enable shock in dark API and 2. increase burst duration
4. Wait until the robot has driven through dark and bright spaces to ensure synaptic plasticity has occurred (this will vary depending on the map. You might need to move the robot to an area where it will cross bright and dark spaces)
5. Use the postman collection to execute APIs 3 and 4 to disable the shock and to reduce the motor power
