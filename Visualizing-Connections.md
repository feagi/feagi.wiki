# Introduction
The primary representation of FEAGI's artificial brain is via GODOT. To prevent GODOT from being overwhelming, we didn't provide the capability of visualizing connectivity between cortical areas, voxels, or neurons. The two tools we currently have to visualize the connectivity are syn_vis and cortical connectome mapping. 


# Syn_vis
To visualize synapses between individual voxels, we created a tool called syn_vis that uses matplotlib to help visualize all the synaptic connections between two cortical areas in 3D. Syn_vis works by finding the specified cortical area ids within a saved connectome and allows a user to visualize the connections between the two regions. Additionally, it allows you to visualize the connections within a cortical area if you use cortical area id for the destination and source cortical area.

**Demonstrating the synaptic connections between two cortical areas**
![image](https://user-images.githubusercontent.com/52722031/176710129-e74a8c9a-c5d1-453c-9347-d2760e71225a.png)

## How to Use Syn_vis
COMING SOON

# Cortical Connectome Mapping
This tool helps visualize a higher level of connectivity between cortical areas. It only displays information regarding the presence of one or more synapses between cortical areas, but not between individual voxels. This helps provide a general overview of how the cortical areas in a connectome are related. It displays each cortical area ID as a node, and the presence of one or more synapses as an edge.

![Connectome Mapping Visualization](https://user-images.githubusercontent.com/52722031/177621879-067829fa-d365-42fc-9bf3-824c34a93a7c.png)

## How to Use the Tool
1. In order to use the Cortical Connectome Mapping tool, you need to run FEAGI with an additional command then the one listed in the introductory tutorials and deployment guide. This will allow the FEAGI logs to be printed to the terminal or command prompt. Run the following commands in the terminal.   
  a. `docker compose -f feagi.yml up -d`  
  b. `docker compose -f feagi.yml logs feagi --follow`  
2. After launching FEAGI and loading a genome, navigate to the API DOCs (For additional information on how to do this, please click [here](https://github.com/feagi/feagi/wiki/APIs#accessing-the-apis))
3. Scroll down to the Connectome section of the API DOCs and select the `v1/feagi/connectome/properties/mappings`
![Connectome Mapping Tutorial](https://user-images.githubusercontent.com/52722031/177622126-e046dff2-58c8-4e0f-9839-1e2ba3e0090e.png)
4. Press execute. After pressing execute, go to the command line and look at the logs. In the feagi logs you will see something like this. 

```
t_mred t_mred
t_mred t__mot
t_1pro t_1pro
t_1pro t_1ind
t_2pro t_2pro
t_2pro t_2ind
i__pro t__pro
t__pro t_1pro
t__pro t_2pro
t__mot o__mot
i__bat t_mred
```

5. Open a new browser tab and navigate to https://csacademy.com/app/graph_editor/
6. Paste the data from the logs under graph data in the left sidebar.

![Graph_editor T](https://user-images.githubusercontent.com/52722031/177625687-5b010dca-8c9c-4ce4-aa78-00eb6b687028.png)

7. Click custom labels at the top to ensure you are visualizing the IDs of the cortical areas. 

