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

<img width="1016" alt="image" src="https://github.com/feagi/feagi/assets/26581495/10926055-5024-41cc-90be-2c02607f5203" width=50% height=50%>


## Loading a genome
1. From top menu, select Genomes.


![image](https://github.com/feagi/feagi/assets/65916520/d3984ab3-3693-4892-8dcc-02f673c1e560)

2. Barebone is a genome that starts from scratch. It's useful for people who want to build from the ground up. The Essential genome is essentially a default sample. It includes vision, motor functions, and the mapping between vision and motor. 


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


