# What is a genome?
* Genomes are FEAGI resources which define the connections of cortical areas for the FEAGI neural networks. The reason it is called a genome is due to the structure of the data. The structure allows for evolutionary algorithms to mutate and crossover individual genes, leading to more intelligent and capable neural networks. 
* COMING SOON: parameters regarding robot embodiment will also be included in the genome to allow for brain and body to co-evolve. 

# Components of a genome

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

# Creating a cortical area



# Setting your own default genome in FEAGI
 The default selected Genome is is an example `static_genome.py`, located in *feagi/src/evo/*. FEAGI defines which genome to be used at line 72 of `feagi.yml` in *feagi/docker/*.  


# Defining Synaptic Rules for a cortical area
** Insert link to synaptic connectivity documentation **
