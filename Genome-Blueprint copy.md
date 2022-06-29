Updated 4/7/2022

# About SMART Car
Neuraville/smart-car is a space for organizing our thoughts surrounding the neurorobotics goals we have planned for the FEAGI platform. Much of the development in this space will involve creating genomes for generation and testing.

# Genomes
Genomes are FEAGI resources which define the connections of cortical areas for the FEAGI neural networks. The default selected Genome is is an example `static_genome.py`, located in *feagi/src/evo/*. FEAGI defines which genome to be used at line 72 of `feagi.yml` in *feagi/docker/*.  

## Blueprint
The Genome declares a library of values/lists, one of the most imporant being the blueprint. The blueprint defines the characteristics of each cortical region, and the connections between the cortical regions. The [FEAGI ReadMe](https://github.com/Neuraville/feagi/blob/staging/src/evo/README.md) defines the structure of the genome. There are many nuances to the nomenclatures of the genes defined in the blueprint. Specifically in the Group id and Gene id. The following tables are an attempt to provide some context for these values. 

### Group id
| Value | Name | Description |  
| ----------- | ----------- | ----------- |
| o__mot | Motor OPU | Motor OPU |
| i__mot | Motor IPU | Motor IPU|
| i__bat | Battery IPU | Battery IPU |
| i__inf | Infrared Sensor IPU | Infrared Sensor IPU |
| i__pro | Proximity IPU | Proximity IPU |
| t__mot | Motor Thalamus | Motor Thalamus |

### Group Classifier
| Value | Group Classifier | Description |
| ----------- | ----------- | ----------- |
| cx | Cortical Parameters | Cortical Parameters |
| nx | Neuron Parameters | Neuron Parameters |
| xx | Tool Parameters | Tool Parameters |
| sx | Statistics | Statistics |

### Gene id-Value Type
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



## Neighbor Locator Rules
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
Wild-cards include `"*"` and `"?"`. `"*"` encompases all voxels for the specific coordinate; `"?"` matches voxels in said coordinate one-to-one from the source to the destination.  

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
