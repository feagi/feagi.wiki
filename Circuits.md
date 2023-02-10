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
2. create an indicator neuron using the "add new cortical area" feature

![Screenshot 2023-02-10 at 4 22 38 PM](https://user-images.githubusercontent.com/116827870/218199977-77c112da-8c4d-4f95-8cee-1ddaf9673365.png)

3. set the firing threshold (FT) of the indicator neuron to be greater than the individual postsynaptic potential (PSP) of the source neuron (so that only when the two source neurons fire, the indicator fires)

ex: FT > PSP1, FT > PSP2

4. set the postsynaptic potential of the source neurons so that only the sum of both source neuron firing can initiate the firing of indicator

ex: PSP1 + PSP2 > FT

5. set an appropriate leak for the indicator neuron so that multiple stimulations from one source neuron will not activate the indicator (indicator fires exclusively when TWO inputs are there)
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

1. create two source neurons using the "add new cortical area" feature
2. create an indicator neuron using the "add new cortical area" feature
3. set the postsynaptic potential of the individual source neuron to be greater the firing threshold of the indicator (firing of either source neuron triggers the firing of the indicator)

ex: PSP1 > FT, PSP2 > FT

4. check if the gate is behaving correctly using the truth table
# Tutorial 3: XOR Gate
XOR gate is a circuit that outputs a logical “1” if the two inputs are different values.
INPUT A | INPUT B | OUTPUT
-- | -- | --
0 | 0 | 0
0 | 1 | 1
1 | 0 | 1
1 | 1 | 0
# Tutorial 4: NOR Gate
XOR gate is a circuit that outputs a logical “1” only when the two inputs are "0".

INPUT A | INPUT B | OUTPUT
-- | -- | --
0 | 0 | 1
0 | 1 | 0
1 | 0 | 0
1 | 1 | 0
