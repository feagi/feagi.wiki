These tutorials are intended to guide you through how to create the most common logic gates: AND gate, OR gate, XOR gate, NOR gate, and SR latch, etc.

# Tutorial 1: AND Gate
![Screenshot 2023-02-10 at 3 09 57 PM](https://user-images.githubusercontent.com/116827870/218188153-d925a3e7-b918-4944-a74d-adc4a90ac4cc.png)
1. create two source neurons using the "add new cortical area" feature
2. create an indicator neuron using the "add new cortical area" feature
3. set the firing threshold (FT) of the indicator neuron to be greater than the individual postsynaptic potential (PSP) of the source neuron (so that only when the two source neurons fire, the indicator fires)
ex: FT > PSP1, FT > PSP2
4. set the postsynaptic potential of the source neurons so that only the sum of both source neuron firing can initiate the firing of indicator)
ex: PSP1 + PSP2 > FT
5. set an appropriate leak for the indicator neuron
6. check if the gate is behaving correctly using the truth table below
![Screenshot 2023-02-10 at 3 02 02 PM](https://user-images.githubusercontent.com/116827870/218186711-ac384a60-61d8-4e7e-9936-9b19d1b129e0.png)

# Tutorial 2: OR Gate
# Tutorial 3: XOR Gate
# Tutorial 4: NOR Gate
