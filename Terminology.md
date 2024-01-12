This page is intended to provide a list of terminologies and common terms used throughout the documentation. These terms should help those with limited prior knowledge of neuroscience, computer science, or robotics to navigate our documentation. If there are other terms you encounter and don't understand, please reach out to us and we will make sure to add it to help others in the future. Please note that neuroscience terms used in our documentation are biologically inspired and not intended to model biology exactly. 

**Artificial Brain (Robot Control System)**
* A system consisted of a combination of hardware and software working in harmony to process internally and externally 
  generated information.

**Connectome (Artificial Neural Network)**
* A centralized or distributed data structure representing the physical structure and properties of a working artificial 
  brain consisted of artificial neurons and the synaptic connectivity in between them.

**Genome (Neural Network Parameters File)**
* A data structure containing a set of properties needed to build a Connectome

**Genome repository (Database of configuration files)**
* A distributed or centralized database housing a collection of genome instances

**Gene (Parameter)**
* A portion of the genome capturing the properties of a particular section of the artificial brain

**Cortical Area (Neural Network Layer)**
* A virtual 3D space consisted of a collection of neurons scattered across its virtual 3d space

**Neurogenesis (Creation of a Neuron)**
* The process of reading neuron properties from the genome, creating an entry in the connectome, and having the 
  associated with a particular cortical area

**Synaptogenesis (Creation of neural network edges or connecting between neurons)**
* The process of reading rules of connectivity from a neuron to its neighbors from the genome and creating an entry in 
  the connectome and associated with a neuron outlining the information about the neighboring neuron it is connected with

**Input Processing Unit (IPU)**
* A software program designed to create an interface between an input device such as a microphone or camera and the 
  connectome by translating the data packets received from the input device to a set of neuronal stimulation as part 
  of the connectome

**Output Processing Unit (OPU)**
* A software program designed to create an interface between the connectome and with an output device such as a speaker by 
  translating the neuronal activities as part of a specific region of connectome to data packets so the output device 
  can process it.

**Neuron Processing Unit (NPU)** 
* A software program designed to process all the operations associated with neuron firing across the entire connectome