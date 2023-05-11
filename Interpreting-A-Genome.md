# Overview
* [What is a Genome?](#What-is-a-Genome?)
  * System Requirements
* [Blueprint](#Blueprint)
    * [Expression Parameters](#Expression-Parameters)
    * [Cortical ID](#Cortical-ID)
      * [Special Cortical IDs](#Special-Cortical-IDs)
    * [Gene Classifier](#Gene-Classifier)
    * [Encoding ID](#Encoding-ID)
    * [Value Type](#Value-Type)
      * [Example](#Example)
* [Neuron Morphologies](#Neuron-Morphologies)
* Species


# What is a Genome?
The genome is a data structure comprised of key-value pairs that provides user-configurable anatomical and physiological parameters to FEAGI for artificial brain development. The [neuroembryogenesis module](https://github.com/feagi/feagi/blob/staging/src/evo/neuroembryogenesis.py) processes genome data and generates virtual anatomical features within the artificial brain, such as cortical areas, cortical layers, neurons and synapses. Users can generate an artificial brain capable of processing various input data types and generating desirable behavior in a medium (ex: a robot) solely through modification of the seed genome. 

Our genomes are currently written in python, so in order to create or edit a genome, you will need to have a python IDE such as pycharm or VS Code. If you are already familiar with the structure of the genome and want to edit the genome, follow [these instructions](https://github.com/feagi/feagi/wiki/Editing-a-Genome). The genome is essentially a dictionary. There are multiple sections of that dictionary. 
1. [Blueprint](#Blueprint) - this section defines the structure, connectivity, and properties of cortical areas
2. [Neuron Morphologies](#Neuron-Morphologies) - this section defines ways that synapses can be formed
3. Species - this section defines information regarding the physical car

# Blueprint
The Genome declares a library of values/lists, one of the most imporant being the blueprint. The blueprint defines the characteristics of each cortical region and the connections between the cortical regions. There are many nuances to the nomenclatures of the genes defined in the blueprint. Specifically in the Group id and Gene id. The following sections are an attempt to provide some context for these values. 

The existing genomes contain cortical areas nested under the `"blueprint"` key in `src/evo/static_genome.py` and are useful examples for creating new cortical areas. Other keys at the `"blueprint"` level are used for defining neurophysiologic and synaptogenic properties within a cortical area.

**There five components of the gene:**
1. [Expression Parameters](#Expression-Parameters)
2. [Cortical ID](#Cortical-ID)
3. Gene Classifier
4. Encoding ID
5. Value Type

![Genome Interpretation Screenshot](https://user-images.githubusercontent.com/52722031/177816754-68cee85d-3258-4533-b9e5-c1465e386c03.png)

## Expression Parameters
The first 8 symbols of a gene are called the expression parameters. The position of the characters matters, as a value in each position represents different things.

#### Reserved Characters `XXXXX___` 
The first five characters are reserved, meaning a character in those positions will not have an impact on the function of the genome. They are purposely left blank for future parameters that may be incorporated into the genome. 
#### Gene Expression Switch `_____X__`
The sixth character within the expression parameters represents the gene expression switch. The value of this character must be either 1 or 0. Take care when disabling genes. Some genes are required for the creation of cortical areas and errors may arise if particular genes are not expressed.
#### Evolvability Switch `______X_`
The seventh character represents the gene evolvability switch. The value of this character must be either 1 or 0. This determines what genes can be mutated or crossed over during evolution and which genes need to remain the same. If we are creating a genome for an embodiment of a physical robot that has four motors, we might not want to evolve the genes directly relating to the size of the motor activation cortical region because the brain would no longer be properly coupled to the body.
| Value      | Meaning |
| ----------- | ----------- |
| 0      | The gene will not be evolved       |
| 1   | The gene will be evolved        |

#### Gene Type `_______X`
The gene type represent what specific aspects of the brain the gene relates to. Currently all of the genes in the blueprint section use the value `c`.
| Value      | Meaning |
| ----------- | ----------- |
| c      | cortical      |
| r   | growth rule     |
| b | brain level |

## Cortical ID
The next six characters in the genome represent the Cortical ID. In the blueprint section, all genes are regulating properties of a specific cortical area. Each gene in the blueprint section with the same Cortical ID will be applied to the same cortical area. The cortical area ID is six characters and can include any combination of numbers and letters. 

### Special Cortical IDs
Particular Cortical IDs in the blueprint define cortical regions with preset functionalities. These cortical areas are Input Processing Units (IPUs), which translate information from an input device such as a microphone or camera into a format interpretable by the connectome or Output Processing Units (OPUs), which translate the neuronal activities as part of a specific region of the connectome to data packets interpretable by an output device such as a motor.. All the current IPUs and OPUs are listed below


| Cortical ID | Cortical Region Name | Description |  
| ----------- | ----------- | ----------- |
| o__mot | Motor OPU | Converts activation of particular voxels into activation of the motors in the simulated or physical robot  |
| i__mot | Motor IPU | Gets activated in response to movement of the motors (proprioceptive input) |
| i__bat | Battery IPU | Activation correlates to the level of battery charge |
| i__inf | Infrared Sensor IPU | Converts data from infrared sensors into neuronal activation  |
| i__pro | Proximity IPU | Converts data from ultrasonic sensors into neuronal activation|

**TODO: Add information regarding specific usage of IPUs and OPUs, add missing special cortical areas, and information on how to interpret the data in Godot for those areas, etc.**

## Gene Classifier
The gene classifier represents what type of parameters the encoding ID is representing. This is related to the genome processor in the evolutionary folder. 

| Value | Group Classifier | Description |
| ----------- | ----------- | ----------- |
| cx | Cortical Parameters | Cortical Parameters |
| nx | Neuron Parameters | Neuron Parameters |
| xx | Tool Parameters | Tool Parameters |
| sx | Statistics | Statistics |

## Encoding ID
From  `genome_processor.py` Line 257
| Gene | Name | Type | Description |
| ----------- | ----------- | ----------- | ----------- |
| _n_cnt-i | Cortical Neuron Count | Integer | number of neurons in each voxel|
| gd_vis-b | Visualization | Boolean | whether Godot visualizes the cortical area or not |
| __name-t | Cortical Name | Text | name of cortical area |
| _group-t | Group ID | Text | the type of the cortical area, e.g. IPU, OPU, thalamus, etc |
| rcordx-i | relative coordinate X | Integer | location on the x axis the cortical area appears in Godot visualization relative to the origin |
| rcordy-i | relative coordinate Y | Integer | location on the y axis the cortical area appears in Godot visualization relative to the origin |
| rcordz-i | relative coordinate Z | Integer | location on the z axis the cortical area appears in Godot visualization relative to the origin | 
| ___bbx-i | block boundaries X | Integer | the size of each block along the x axis |
| ___bby-i | block boundaries Y | Integer | the size of each block along the y axis |
| ___bbz-i | block boundaries Z | Integer | the size of each block along the z axis |
| synatt-i | synapse attractivity | Integer | synapse attractivity | 
| pstcr_-f | postsynaptic_current | Float | value of postsynaptic current. |
| pstcrm-f | postsynaptic_current_max | Float | maximum potential for improvement of the connection between two neurons through long term potentiation (positive relationship when firing together) |
| plst_c-f | plasticity_constant | Float | plasticity constant represents tha value in which synaptic strength is increased or decreased between cortical regions. Plasticity flag in the dstmap-d gene needs to be enabled between cortical regions for this rule to take effect. | 
| fire_t-f | firing_threshold | Float | firing threshold of the neuron | 
| refrac-i | refractory_period | Integer | refractory period in unit of burst | 
| leak_c-f | leak_coefficient | Float | amount of membrane potential leakage between activations |
| c_fr_c-i | consecutive_fire_cnt_max | Integer | consecutive_fire_cnt_max | 
| snooze-f | snooze_length | Float | snooze_length | 
| de_gen-f | degeneracy factor | Float | degeneracy factor |  
| dstmap-d | cortical mapping distance | Dictionary | mapping of cortical regions, see neighbor locator rules below for more details on how to define the mapping |


## Value Type
Value type is directly related to encoding ID.

## Example 

The figure above shows the structure of a single "gene" ID that is associated with a user-defined value and is part of a cortical area. The sections and sub-sections of the gene ID indicate the cortical area property it encodes. As an example, consider the following gene ID:

    "_____10c-i__inf-nx-___bbx-i"

Using the gene ID decoder above, we can determine that this is a non-evolvable, cortical-level infrared IPU `(...-i__inf-...)` gene that is associated with an integer `(...-i)` value which represents the infrared IPU cortical area block boundary x-dimension magnitude `(...-___bbx-...)`. The following image shows the genes comprising the infrared IPU cortical area and their corresponding values:

![IR IPU Sample Genome](https://user-images.githubusercontent.com/52722031/176915243-16c3a72f-e2f3-4178-954b-6e20dc2a3c20.png)

# Neuron Morphologies
### Rule Definition
```python
"neuron_morphologies":{
    "rule_name": {
        "vectors": [a, b, c],
        "patterns": [[x1, y1, z1], [x2, y2, z2]]
    }
}
```
Rules are defined in the genome under `neuron_morphologies` in the format above.  

`vectors` form simple connections from one cortical area to the other or within one cortical area. Assume we have a voxel at coordinate (x, y, z) in the source cortical area. When the `vectors` parameter is defined as [a, b, c], said voxel will form connection with the voxel at (x+a, y+b, z+c) in the destination cortical region.  

`patterns` allows for more customization. It matches voxels in the source cortical region to voxels in the destination using a combination of wild-cards and exact coordinates.  

`Composite` allows for segmentation of information from a cortical area. You define a seed (the sampling frame). In pattern section, "C" stands for "choose" and S stands for "skip". The mapper is where you select what kind of projection do you want/how do you want the sampled information to be projected onto the next cortical area.
       * For example, if you choose the seed/sampling frame to be 8 x 8 x 1, it will break down the information of a 64 x 64 x 1 cortical area into small chunks/squares of 8 x 8 x 1. If you set C = 1 and S = 0, it will sample every square of information. If you set C = 1 and S = 1, it will sample every other square of information, because it will always skip the next one (choose one and skip one). If you select the mapper to be "projector", it will project and fit the 8 x 8 x 1 information into the next cortical area with whatever size.

Wild-cards include `"*"` and `"?"`. `"*"` encompases all voxels for the specific coordinate; `"?"` matches voxels in said coordinate one-to-one from the source to the destination.  

### Rule Examples
Here are a few examples to further illustrate the power of patterns, assume we have voxel (1, 2, 3) in the source cortical region:  
When patterns = [[1, *, 3], [0, 0, 0]], all voxels in the source with x = 1 and z = 3 will form connections with voxel (0, 0, 0) in the destination.  
When patterns = [[1, 2, 3], [*, ?, 5]], the voxel will form connections with all voxels with y = 2 and z = 5 in the destination.

The genome also defines special rules for connections between cortical regions. In this case, we don't need to further define `vectors` or `patterns`; we can simply set the parameter `function` to `True` in rule definition and FEAGI will handle the rest.  
The rules are defined in `synapse.py`, located in *feagi/src/evo/*. In turn the dictionary of rules call methods withhin `synaptogenesis_rules.py` also located in *feagi/src/evo/*. For ease of reference, These rules have been documented here.
| Rule | Description | 
| ----------- | ----------- | 
| expander_x | This rule represents a unique combination of all blocks from the source cortical area on the destination side in x dim. |
| reducer_x | Acts in reverse of the expander rule. It reduces the combination of various blocks down to its building blocks representation through synaptic connections. |

### Rule Usage
To use the rules, we can declare the chosen rule under the source cortical region using the parameter `dstmap-d` as described in the Blueprint section of this README.  
```python
"_____10c-______-cx-dstmap-d": {"destination_cortical_id": [morphology_id, morphology_scalar,postSynapticCurrent multiplier, plasticity flag]}
```
For example, define the rule below in neuron_morphologies:
```python
"lateral_+x": {
    "vectors": [[1, 0, 0]]
}
```
To use this rule, we would declare it in the blueprint:
```python
"_____10c-i__src-cx-dstmap-d": {"t__dst": ["lateral_+x", [1, 2, 1], 1, False]
```
The function of postsynaptic current multipler and plasticity flag are intuitive and self-explanatory.  

Morphology scalar is a multiplier applied on the coordinate of the destination voxel and one more way of customizing the connections between cortical regions. For example, with the definiton and declaration above, the source voxel (1, 1, 1) will be connected to (2, 1, 1) according to the rule. However, with the morphology scalar, it will actually be connected to destination voxel (2, 2, 1) as the y axis has been multiplied by 2.

