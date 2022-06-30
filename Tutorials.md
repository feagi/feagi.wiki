These tutorials are intended to provide an introduction to some of the most important features in FEAGI. All tutorials assume you have already cloned the GitHub repository. If you haven't done that yet, please follow [these](https://github.com/feagi/feagi/wiki/Deployment-(for-the-public)) instructions.

# Tutorial 1: Getting started with FEAGI
This tutorial will detail everything needed to get feagi up and running. First we will review launching the gui, how to load a genome, and review some of the terminology used across the platform and throughout the documentation. VIDEO COMING SOON
## Launching the GUI
1. If you haven't yet cloned and built the feagi repository, please follow the instructions listed here
2. In the command line, navigate to the feagi folder on your local device.
3. Change the directory to the docker folder by executing the command ```cd docker```
4. Create an instance of the GUI by running the command
``` docker compose -f feagi.yml -f feagi.private.yml down ```
5. Open a browser and navigate to http://localhost:3000/
6. After a few seconds, the GUI will appear 
![image](https://user-images.githubusercontent.com/52722031/176264757-183931e2-7e31-4e6f-8611-ec4a4c4d4c2e.png)
## Selecting a genome
1. For this tutorial, select the virtual robot option. You will arrive on a page that looks like this
![image](https://user-images.githubusercontent.com/52722031/176265882-264a48ce-5299-49ce-99dd-2f046dcf3389.png)
2. Select the default genomes option to choose from a list of preset genomes. You will then arrive on a page that looks like this. 
![image](https://user-images.githubusercontent.com/52722031/176266487-aa9df1eb-aea9-4c7a-a83a-668ad7dd4d9b.png)
3. For this tutorial, we will select the default genome.
4. Once we load a genome, two main panels will be displayed. On the left hand side is an interactive representation of the [artificial brain] (INSERT LINK). On the Right is the [simulation environment](insert link).

## Interacting with the artificial brain and the simulation environment

1. The artificial brain simulation is interactive. To move around the simulation use the up, down, left, and right. To zoom in and out, use the Q,E, keys. To rotate use the A, W, S, D keys.
2. To stimulate a voxel within a cortical area, click on a the voxel. This voxel should now appear green. Any green voxels will be stimulated when the space bar is pressed. To deselect all of the voxels, press the fn-del keys at the same time. 

* What is a voxel? What is inside a voxel? How are voxels connected? Voxels can represent one or many neurons

* Each cortical area consists of one or more voxels. 
* Inside each voxel, there are one or more neurons. For the purposes of this demonstration, each voxel will only have one neuron. This indicatesWhen that neuron is active, it will send signals to 
 
3. Here is some terminology that will be consistently used in the platform:
* Each named group is considered a cortical area. A cortical area consists of one or more voxels.
* voxels can be connected to each other in different ways. To learn more about the connectivity patterns [click here](INSERT LINK). 
* A voxels can be three colors each with a different meaning
  * Red: This means the voxel is active on a particular burst
  * Grey: This means a voxel is not active on a particular burst
  * Green: If the space bar is pressed, any of the green voxels will become activated

In our system there are Input Processing Units (IPUs) and Output Processing Units (OPUs). These processing units are the interface between the artificial brain and the simulated or physical environment. To learn more about all of the currently supported IPUs and OPUs, click here (INSERT LINK). In the default genome for this tutorial you can see multiple IPUs and OPUs as follows:
  * Infrared IPU - converts data from infrared sensors on the physical robot into a cortical structure
  * Motor OPU - converts cortical activation into commands that control the motors of the robot


Using the GUI: When you first launch the GUI, there are multiple preset 
Uploading a genome
Describe IPU and OPU
interacting with Godot and gazebo (potentially a video)
Diagram Displaying the components and terminology (aka gazebo, Godot, etc.)
stimulating particular cortical regions using space
Tutorial 2: Learning to use the tools
Upload associative learning genome
enable grafana
create stimulation protocol
visualize LTP/ synaptic plasticity with Grafana
Tutorial 3: Creating your own genome
create your own genome (either using the GUI or using code)
Explanation of the different genes for each cortical area