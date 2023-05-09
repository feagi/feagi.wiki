# Outline
* [Overview](#Overview)
* [Navigating The Brain Visualizer](#Navigating-The-Brain-Visualizer)
* [What am I looking at?](#What-am-I-looking-at?)
* [Menu Functions](#Menu-Functions)
* [Parameters Definition](#Parameters-Definition)

# Overview
Godot is a game engine that allows us to create a 3D interactive environment in which to visualize the artificial brain. Our interactive brain visualizer allows users to visualize the structure and function of the artificial brain, as well as providing stimulation capabilities to individual regions of the artificial brain.

# Navigating The Brain Visualizer
The artificial brain simulation is interactive. To make navigation of the interactive brain simulation and the environment simulation distinct, we use different navigation mechanisms for each. To interact with the brain visualizer, use the keyboard. To interact with the environment simulation, use your mouse and scroll bar. 

To navigate the interactive brain visualizer use the following keys:
* **Translation**: left and right arrows, Q and E keys
* **Rotation**: A, W, S, D keys
* **Zoom**: up and down arrows 
* **Voxel selection:** Click on a voxel using the mouse to select/ deselect it
* **Voxel deselection:** To deselect all voxels use the fn-del keys 
* **Voxel Activation:** space bar

The red structure represents the origin in Godot. This structure shows the X, Y, Z axis. 

# What am I looking at?
### Cortical Areas
When you [load a genome](https://github.com/feagi/feagi/wiki/Tutorials#loading-a-genome), you will see clusters of voxels. Each cluster of voxels represents a cortical area. The label above each cortical area represents the cortical area name (not to be confused with the cortical area ID). Parameters that define the structure and connectivity between cortical areas are defined in the [genome](https://github.com/feagi/feagi/wiki/Interpreting-A-Genome). The dimensions of the cortical areas defined in the genome refer to the width, length, and height of a cortical area in number of voxels. Cortical areas must have visualization enabled (see [Enable cortical areas for visualization in Godot environment](https://github.com/feagi/feagi/wiki/Godot/_edit#enable-cortical-areas-for-visualization-in-godot-environment)) to appear in the Godot environment. 

![Cortical Area and Voxel Label Godot](https://user-images.githubusercontent.com/52722031/177412067-0509f93f-1a52-4e6f-a9de-1daee6e87432.png)

### Voxels
Each cortical are is comprised of voxels (i.e. blocks), which can be populated with neurons capable of forming synapses. As cortical activity is generated and propagates through the artificial brain, data describing the general dimensions of the area and locations of voxels with active (i.e. firing) neurons are transmitted to Godot for visualization. 

In the Interactive Brain Visualizer, a voxel can be one of three colors:
  * **Red**: The voxel is active
  * **Grey**: The voxel is not active
  * **Green**: If the space bar is pressed, the green voxels will become activated on the next burst

![Color Voxel Labels Godot](https://user-images.githubusercontent.com/52722031/177412460-66507ad8-7541-4823-8b33-249c90a019a6.png)

A voxel becomes green when clicked. To stimulate the green voxels, press the space bar. They will then turn red on the subsequent burst. To deselect all selected voxels, press the fn-delete keys at the same time. 

### Menu Functions
* System Refresh Rate: the maximum rate at which the neurons are firing in the system?
* Cortical Area: Here you can look at all cortical areas. The add button allows you to create new cortical area
* Neuron Morphologies: Here you can find all the mapping rules. The add button allows you to create new mapping rules.

# Parameters Definition


Parameters | Definition
-- | --
Voxel Neuron Density |  
Synaptic Attractivity |  
Postsynaptic Potential |  
PSP Max | The maximum PSP the neuron can send (applicable in LTP/plasticity/learning)
Plasticity Constant |  
Firing Threshold | The threshold at which the action potential is generated (result of incoming PSP)
Refractory Period | How many bursts that neuron will rest for after every action potential
Leak Constant | How much the membrane potential will go down by (incoming PSP - leak constant = membrane potential)
Leak Variability |  
Threshold_inc |  
Consecutive Fire Count | How many times the neuron will fire consecutively (related to snooze period)
Snooze Period | How many times the neuron will rest for after firing consecutively (
Degeneracy Constant |  
PSP Uniformity | Whether if the PSP that the neuron will be sending are going to be distributed (TRUE = the postsynaptic potential will be divided among the number of downstream destinations)(False = the postsynaptic potential you set will not be divided)
Charge Accumulation | Whether the incoming PSP will accumulate in the neuron(TRUE = PSP will accumulate)(FALSE = if incoming PSP does not exceed firing threshold, it will not change the membrane threshold/will not accumulate)



Parameters | Definition
-- | --
Voxel Neuron Density |  
Synaptic Attractivity |  
Postsynaptic Potential |  
PSP Max | The maximum PSP the neuron can send (applicable in LTP/plasticity/learning)
Plasticity Constant |  
Firing Threshold | The threshold at which the action potential is generated (result of incoming PSP)
Refractory Period | How many bursts that neuron will rest for after every action potential
Leak Constant | How much the membrane potential will go down by (incoming PSP - leak constant = membrane potential)
Leak Variability |  
Threshold_inc |  
Consecutive Fire Count | How many times the neuron will fire consecutively (related to snooze period)
Snooze Period | How many times the neuron will rest for after firing consecutively (
Degeneracy Constant |  
PSP Uniformity | Whether if the PSP that the neuron will be sending are going to be distributed (TRUE = the postsynaptic potential will be divided among the number of downstream destinations)(False = the postsynaptic potential you set will not be divided)
Charge Accumulation | Whether the incoming PSP will accumulate in the neuron(TRUE = PSP will accumulate)(FALSE = if incoming PSP does not exceed firing threshold, it will not change the membrane threshold/will not accumulate)

