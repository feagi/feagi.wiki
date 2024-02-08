These tutorials are intended to provide an introduction to some of the most important features in FEAGI. All tutorials assume you have already cloned the GitHub repository. If you haven't done that yet, please follow [these](Deployment-Guide) instructions.

# Tutorial 1: Getting Started With FEAGI
This tutorial will detail everything needed to get feagi up and running. First we will review launching the gui, how to load a genome onto a virtual robot, and review some of the terminology used across the platform and throughout the documentation. VIDEO COMING SOON
## Launching the GUI
1. If you haven't yet cloned and built the FEAGI repository, please follow the instructions listed in the [Deployment Guide](Deployment-Guide)
2. In the command line, navigate to the feagi folder on your local device.
3. Change the directory to the docker folder by executing the command ```cd docker```
4. Create an instance of the application by running the command
``` docker compose -f playground.yml up -d ```
5. Open a browser and navigate to http://localhost:4000/
6. After a few seconds, the GUI will appear 

<img src="https://user-images.githubusercontent.com/26581495/182189232-4b5ecc2b-5130-42bb-a577-c4fd1dda02de.png"  width=50% height=50%>

## Loading a genome
1. For this tutorial, select the virtual robot option.
2.  You will then arrive on the Select Environment Map page. Select the checkerboard map
<img src="https://user-images.githubusercontent.com/52722031/184401947-ffc23d60-e9d1-4b85-a9af-5b8bbf69385c.png"  width=50% height=50%>
  
3. You will now see the select a robot page. Select the smart car robot.
<img src="https://user-images.githubusercontent.com/52722031/184402718-278dd2fd-c90f-4790-be47-b72a25159779.png"  width=50% height=50%>
  
4. Now we will see the genome mode selection page. Select the Sample Genomes option.
<img src="https://user-images.githubusercontent.com/26581495/182188768-fc09bb91-d32f-43f7-8331-5da1d22b7308.png"  width=50% height=50%>


5.  You will then arrive on a page giving you options of sample genome. Select the tutorial 1 genome. 
<img src="https://user-images.githubusercontent.com/26581495/182189457-0e249a9a-887f-44b5-9c2a-e531a2761275.png"  width=50% height=50%>   

6. You will be directed to the monitoring page where two main panels will be displayed. On the left hand side is the [interactive brain visualizer](Interactive-Brain-Visualizer). On the right is the [environment simulation](Environment-Simulation).

![Screen Shot 2022-07-11 at 4 09 31 PM](https://user-images.githubusercontent.com/52722031/178349613-9b91ed37-bd64-40fe-b6f9-c4d45dc01195.png)


## Interacting with the artificial brain and the environment simulation
First checkout our pages on the [Interactive Brain Visualizer](Interactive-Brain-Visualizer) and the [Environment Simulation](Environment-Simulation) to learn more about navigating and interacting with the panels.

### Connecting Sensory Input and Motor Output
As soon as you load the default genome, you will see the car begin to move. This genome uses data collected from the infrared sensors to control the motors of the robot. If a sensor detects that the car is on a dark surface, a corresponding voxel in the detect_dark (also known as the [IR IPU](https://github.com/feagi/feagi/wiki/Special-Cortical-Areas#infrared-ipu)) cortical area will become active. When one of the voxels in the detect dark cortical area becomes active, which is indicated by a red color. The active voxels in the detect_dark area then activate the move forward cortical area, which activates the motor_OPU, which controls the output of the motors. Additionally, if a robot's sensor detects it is on a bright surface, the corresponding voxel in the detect_bright cortical area (also known as the Inverse IR IPU) will become active. When active, these voxels will then activate the rotate cortical area, which activates a combination of motors that cause the robot to rotate. This simple circuit demonstrates the capacity to use sensory input to guide motor output.

### Resetting the Robot
In order to demonstrate the simplest way to interact with the brain, we will use the cortical area called reset. This is a special cortical area that when activated, will put the robot back to its initial starting position. 
1. Click on the cortical area name reset. The cortical area will be green. 
2. Press the space bar. When the space bar is pressed any green voxels will become active and turn red. You should then see the robot return to its initial starting position on the map.

### Monitoring Membrane potentials

### Loading a different genome


