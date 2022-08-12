# Outline
* [Overview](#Overview)
* [Navigating Godot](#Navigating-The-Brain-Visualizer)
* [What am I looking at?](#What-am-I-looking-at?)

# Overview
Godot is a game engine that allows us to create a 3D interactive environment in which to visualize the artificial brain. 

# Navigating The Brain Visualizer
The artificial brain simulation is interactive. To make navigation of the brain simulation and body simulation distinct, we use different mechanisms to navigate Gazebo and Godot. To interact with Godot, use they keyboard to navigate the artificial brain simulation. To interact with gazebo, use your mouse and scroll bar. 

To navigate Godot use the following keys:
* **Translation**: up, down, left, and right arrows
* **Rotation**: A, W, S, D keys
* **Zoom**: Q, E keys

The red structure represents the origin in Godot. This structure shows the X, Y, Z axis. Click on a voxel to select/ deselect it. To deselect all voxels use the fn-del keys. 

# What am I looking at?
### Cortical Areas
When you [load a genome](https://github.com/feagi/feagi/wiki/Tutorials#loading-a-genome), you will see clusters of voxels. Each cluster of voxels represents a cortical area. The label above each cortical area represents the cortical area name (not to be confused with the cortical area ID). Parameters that define the structure and connectivity between cortical areas are defined in the [genome](https://github.com/feagi/feagi/wiki/Interpreting-A-Genome). The dimensions of the cortical areas defined in the genome refer to the width, length, and height of a cortical area in number of voxels. Cortical areas must have visualization enabled (see [Enable cortical areas for visualization in Godot environment](https://github.com/feagi/feagi/wiki/Godot/_edit#enable-cortical-areas-for-visualization-in-godot-environment)) to appear in the Godot environment. 

![Cortical Area and Voxel Label Godot](https://user-images.githubusercontent.com/52722031/177412067-0509f93f-1a52-4e6f-a9de-1daee6e87432.png)

### Voxels
Each cortical are is comprised of voxels (i.e. blocks), which can be populated with neurons capable of forming synapses. As cortical activity is generated and propagates through the artificial brain, data describing the general dimensions of the area and locations of voxels with active (i.e. firing) neurons are transmitted to Godot for visualization. 

In GODOT, a voxel can be one of three colors:
  * **Red**: The voxel is active
  * **Grey**: The voxel is not active
  * **Green**: If the space bar is pressed, the green voxels will become activated on the next burst

![Color Voxel Labels Godot](https://user-images.githubusercontent.com/52722031/177412460-66507ad8-7541-4823-8b33-249c90a019a6.png)

A voxel becomes green when clicked. To stimulate the green voxels, press the space bar. They will then turn red on the subsequent burst. To deselect all selected voxels, press the fn-delete keys at the same time. 

