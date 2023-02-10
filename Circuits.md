These tutorials are intended to guide you through how to create the most common logic gates: AND gate, OR gate, XOR gate, NOR gate, and SR latch, etc.

# Tutorial 1: AND Gate
AND Gate is a circuit that outputs a logical “1” only when both inputs are "1". 
INPUT A | INPUT B | OUTPUT
-- | -- | --
0 | 0 | 0
0 | 1 | 0
1 | 0 | 0
1 | 1 | 1

To create the AND gate, follow the steps below: 
1. create two source neurons using the "add new cortical area" feature
2. create one indicator neuron using the "add new cortical area" feature
3. make an excitatory connection between the two **afferent** source neurons and the **efferent** indicator using the add feature in "efferent mappings" and the rule "block_to_block" in "mapping definitions"
4. set the firing threshold (FT) of the indicator neuron to be **greater** than the individual postsynaptic potential (PSP) of the source neuron (so that only when the two source neurons fire, the indicator fires)

ex: FT > PSP1, FT > PSP2

4. set the postsynaptic potential of the source neurons so that only the **sum** of both source neuron firing can initiate the firing of indicator

ex: PSP1 + PSP2 > FT

5. set an appropriate leak coefficient value for the indicator neuron so that multiple stimulations from one source neuron will not activate the indicator (indicator fires exclusively when TWO inputs are activated)

ex: leak coefficient > PSP1 or PSP2, leak value < PSP1 + PSP2

6. check if the gate is behaving correctly using the truth table

![and gate](https://user-images.githubusercontent.com/116827870/218196938-3fce24b4-c48d-4ccb-b095-5159b7e3fba0.gif)

# Tutorial 2: OR Gate
OR Gate is a circuit that outputs a logical “1” when either of the two inputs is "1".
INPUT A | INPUT B | OUTPUT
-- | -- | --
0 | 0 | 0
0 | 1 | 1
1 | 0 | 1
1 | 1 | 1

To create the OR gate, follow the steps below: 
1. create two source neurons using the "add new cortical area" feature
2. create one indicator neuron using the "add new cortical area" feature
3. make an excitatory connection between the two **afferent** source neurons and the **efferent** indicator using the add feature in "efferent mappings" and the rule "block_to_block" in "mapping definitions"
4. set the postsynaptic potential of the individual source neuron to be **greater** the firing threshold of the indicator (firing of either source neuron triggers the firing of the indicator)

ex: PSP1 > FT, PSP2 > FT

5. check if the gate is behaving correctly using the truth table

![OR gate](https://user-images.githubusercontent.com/116827870/218203180-ec5354c2-b6b6-443a-8f02-187dfe2c6d93.gif)

# Tutorial 3: XOR Gate
XOR gate is a circuit that outputs a logical “1” if the two inputs are different values.
INPUT A | INPUT B | OUTPUT
-- | -- | --
0 | 0 | 0
0 | 1 | 1
1 | 0 | 1
1 | 1 | 0

To create the XOR gate, follow the steps below: 
1. create two source neurons using the "add new cortical area" feature
2. create two intermediate neurons using the "add new cortical area" feature
3. create one indicator neuron using the "add new cortical area" feature
4. make an excitatory connection between the two **afferent** source neurons and the two **efferent** intermediate neurons using the add feature in "efferent mappings" and the rule "block_to_block" in "mapping definitions"
5. make an excitatory connection between one **afferent** intermediate neuron (excitatory intermediate neuron) and the **efferent** indicator using the add feature in "efferent mappings" and the rule "block_to_block" in "mapping definitions"
6. make an inhibitory connection between one **afferent** intermediate neuron (inhibitory intermediate neuron) and the **efferent** indicator using the add feature in "efferent mappings" and the rule "block_to_block" and setting a **negative** PSP multiplier value in "mapping definitions"
7. set the FT of the excitatory intermediate neuron to be **equal to or less than** the PSP of the one source neuron
8. set the FT of the inhibitory intermediate neuron to be **equal** to the **sum** of the PSP of the two source neurons (better if the two source neurons have the same PSP value)
9. set the leak coefficient value of the inhibitory intermediate neuron to be **equal** to the PSP of one source neuron
10. set the PSP of the excitatory intermediate neuron to be **greater** than the FT of the indicator neuron
11. set the PSP of the inhibitory intermediate neuron to be **greater** than **both** the FT of the indicator neuron and the PSP of the excitatory intermediate neuron
12. check if the gate is behaving correctly using the truth table

![XOR](https://user-images.githubusercontent.com/116827870/218211473-e84eda0a-7c8a-4d62-be2a-2311544350cb.gif)

# Tutorial 4: NOR Gate
XOR gate is a circuit that outputs a logical “1” only when the two inputs are "0".

INPUT A | INPUT B | OUTPUT
-- | -- | --
0 | 0 | 1
0 | 1 | 0
1 | 0 | 0
1 | 1 | 0

To create the XOR gate, follow the steps below: 
1. create two source neurons using the "add new cortical area" feature
2. create one indicator neuron using the "add new cortical area" feature
3. make an excitatory connection between the **afferent** "brain_power" and the **efferent** indicator neuron using the add feature in "efferent mappings" and the rule "block_to_block" in "mapping definitions" (so that the indicator is always on)
4. make inhibitory connections between the two **afferent** source neurons and the **efferent** indicator neuron using the add feature in "efferent mappings" and the rule "block_to_block" and setting a **negative** PSP multiplier value in "mapping definitions"
5. set the FT of the indicator to be **less** than the PSP of the source neuron
6. check if the gate is behaving correctly using the truth table

![NOR](https://user-images.githubusercontent.com/116827870/218217739-ad085d80-f6b4-4a44-86d2-144c8cea2ed6.gif)

# Tutorial 5: SR Latch (NOR gates)

S | R | Q | Q
-- | -- | -- | --
0 | 0 | 1 0 | 0 1
0 | 1 | 0 | 1
1 | 0 | 1 | 0
1 | 1 | 0 | 0

To create the SR latch with NOR gates, follow the steps below: 

