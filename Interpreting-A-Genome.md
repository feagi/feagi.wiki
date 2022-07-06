# What is a genome?
The genome is a data structure comprised of key-value pairs that provides user-configurable anatomical and physiological parameters to FEAGI for artificial brain development. The neuroembryogenesis module (`src/evo/neuroembryogenesis.py`) processes genome data and generates virtual anatomical features within the artificial brain, such as cortical areas, cortical layers, neurons and synapses. Users can generate an artificial brain capable of processing various input data types (via the Input Processing Unit - `src/ipu/source/`) and generating desirable behavior in a medium (ex: a robot) solely through modification of the seed genome. 

**Does this page feel overwhelming?** If so, please follow our [genome editing tutorial]() to get acquainted. 

# Understanding a Genome
Our genomes are currently written in python, so in order to create or edit a genome, you will need to have a python IDE such as pycharm or VScode. The genome is essentially a dictionary. There are multiple sections of that dictionary that we will review here.
1. [Blueprint](#Blueprint) - this section defines the structure, connectivity, and properties of cortical areas
2. Neuron Morphologies - this section defines ways that synapses can be formed.
3. Species - this section defines information regarding the physical car

# Blueprint
The Genome declares a library of values/lists, one of the most imporant being the blueprint. The blueprint defines the characteristics of each cortical region and the connections between the cortical regions. There are many nuances to the nomenclatures of the genes defined in the blueprint. Specifically in the Group id and Gene id. The following sections are an attempt to provide some context for these values. 

The existing genomes contain cortical areas nested under the `"blueprint"` key in `src/evo/static_genome.py` and are useful examples for creating new cortical areas. Other keys at the `"blueprint"` level are used for defining neurophysiologic and synaptogenic properties within a cortical area. Each cortical area belongs to a specific group (`"...-_group-..."`). Each gene in the blueprint section with the same group id will be applied to the same cortical area. 

## Decoding a Gene

![gene_id](https://user-images.githubusercontent.com/52722031/176909718-41b9776f-13f2-4941-8072-3dad1c708d3d.png)


### Group ID

### Group Classifier

### Gene ID

### Value type

### Example 
**INSERT DIAGRAM OF DECODING THE GENOME**

The figure above shows the structure of a single "gene" ID that is associated with a user-defined value and is part of a cortical area. The sections and sub-sections of the gene ID indicate the cortical area property it encodes. As an example, consider the following gene ID:

    "_____10c-i__inf-nx-___bbx-i"

Using the gene ID decoder above, we can determine that this is a non-evolvable, cortical-level infrared IPU `(...-i__inf-...)` gene that is associated with an integer `(...-i)` value which represents the infrared IPU cortical area block boundary x-dimension magnitude `(...-___bbx-...)`. The following image shows the genes comprising the infrared IPU cortical area and their corresponding values:

![IR IPU Sample Genome](https://user-images.githubusercontent.com/52722031/176915243-16c3a72f-e2f3-4178-954b-6e20dc2a3c20.png)

### Special Group IDs
Particular group IDs in the blueprint define cortical regions with preset functionalities. These cortical areas are Input Processing Units (IPUs), which translate information from an input device such as a microphone or camera into a format interpretable by the connectome or Output Processing Units (OPUs), which translate the neuronal activities as part of a specific region of the connectome to data packets interpretable by an output device such as a motor. The current predefined IPUs and OPUs are listed below


| Group ID | Cortical Region Name | Description |  
| ----------- | ----------- | ----------- |
| o__mot | Motor OPU | Converts activation of particular voxels into activation of the motors in the simulated or physical robot  |
| i__mot | Motor IPU | Gets activated in response to movement of the motors (proprioceptive input) |
| i__bat | Battery IPU | Activation correlates to the level of battery charge |
| i__inf | Infrared Sensor IPU | Converts data from infrared sensors into neuronal activation  |
| i__pro | Proximity IPU | Converts data from ultrasonic sensors into neuronal activation|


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

## **Special Cortical Areas**

- IPU
  - i__inf
  - i__bat
  - i__pro


- OPU
  - o__ser
  - o__mot
  - o__bat


- Other
  - ishock
  - _death
  - i_init



# Editing the Genome File
## **Editing the genome file**
- Open the genome file (`src/evo/static_genome.py`) using a text editor or IDE.
- Navigate to the end of the data present under the `"blueprint"` key, which contains all of the existing cortical area definitions, and enter the data defining the new cortical area (it will likely be easier to copy a single existing cortical area definition in the genome, paste it at the end of the file and update the values accordingly).
- Give the cortical area a unique name.
- Enter a group ID (`...-_group-...` - typically `"IPU"` if defining an area for processing input data, `"Memory"` when defining a memory area, etc.).
- Specify a number (integer) of neurons that will populate the cortical area (`..._n_cnt_...`). Note that sparsely populated cortical areas will likely result in diminished neuronal activity.
- If the cortical area being created is connected to other areas, ensure that it is mapped (`...-dstmap-...`) to the destination area using appropriate synaptogenesis rules.
- Specify geometric boundaries (`...-geo_...`) and block boundaries (`...-___bb...`) for the cortical area based on the type/structure of input data.
- The other keys in the cortical area (not mentioned above) can be left as-is with existing values (assuming the user copied an existing cortical area to use as a template).
- Save the genome file.



## **Troubleshooting issues**

After adding the desired data to the genome file, users should confirm that FEAGI is able to create the new cortical area(s). Navigate to the `src/` directory in `feagi/` and run `python3 main.py` to begin FEAGI execution. During FEAGI initialization, a list of cortical areas loaded from the genome are displayed in the terminal output. Ensure that the newly-added cortical areas are present in this list.    

If newly-created cortical areas are not present in the output of FEAGI initialization or users encounter other runtime errors following genome modification, consider the following:    

- **Genome file**
  - Were changes made to the correct genome file? Users should add new cortical areas to `src/evo/static_genome.py`.
- **Genome file syntax**
  - Did the changes made to the genome file introduce syntax errors? Ensure that all new cortical areas are added under the `"blueprint"` key and indented to the appropriate levels. All opening brackets ( `{`, `(`, `[` ) should have a corresponding closing bracket ( `}`, `)`, `]` ), commas ( `,` ) must separate each key-value pair and no values should be empty/blank.



# Setting your own default genome in FEAGI
 The default selected Genome is is an example `static_genome.py`, located in *feagi/src/evo/*. FEAGI defines which genome to be used at line 72 of `feagi.yml` in *feagi/docker/*.  

