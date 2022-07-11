# Overview
Grafana is a tool for visualizing time series data regarding the membrane potentials and post synaptic potentials for individual neurons. 

# Getting Started With Grafana
Grafana is a tool used to get better insights into the artificial brain. This tool allows you to see the membrane potential of individual neurons and the post synaptic potentials created by each synapse. In order to use grafana, first you need to [install FEAGI](https://github.com/feagi/feagi/wiki/Deployment) and [load a genome](). Once those two steps are complete, you can now get started with grafana. Once you have loaded a genome in the GUI and have FEAGI running, follow these steps:
1. Create a new tab or open a new browser window and navigate to http://127.0.0.1:6082. You should land on the grafana home page that looks like this 
![image](https://user-images.githubusercontent.com/52722031/176478665-265f1d73-7a86-4b12-b517-2a393fe0ebd7.png)
2. Select the FEAGI brain activity analyzer from the list of dashboards.
3. No data will currently be displayed. In order to populate grafana we need to use the APIs to say what cortical areas we would like to monitor. 
3. To use the APIs you can either use our postman collection or launch the API docs from the GUI. 
  a. Use our postman collection (instructions coming soon)
  b. To launch the API docs, select the button on the monitoring page that says API docs. This will open a new tab will all of our APIs.
    * Scroll down to the Insights section in the API docs 
![image](https://user-images.githubusercontent.com/52722031/176481652-6895d0e5-5efa-4eaf-9de2-08e059e90237.png)
    * To monitor membrane potential select try it out. 
    * Insert the the cortical area ids that you would like to monitor, such as "i__inf" or "o__mot"
    * Here is an example:
![image](https://user-images.githubusercontent.com/52722031/176482247-a02634a0-6563-4aea-a8a4-d441e42f19f7.png)
    * Refresh the grafana dashboard

**INSERT SCREENSHOT**

# What data can be visualized
In order to increase system performance, the activity of neurons and synapses is not recorded by default. The brain activity monitor will only record the activity of user selected areas. In order to select the areas in which you would like to record, you must use an API. In this section we will review the syntax for those APIs.

## Membrane Potential

## Post-synaptic Potentials


# How to filter the data

# How to alter the dashboard

## Troubleshooting
* If no data appears after using the API check to make sure your syntax in the API call is correct. [Here] are a few examples:
* If your syntax is correct, make sure that you are using the ID of the cortical area and not the name that is displayed in GODOT. [Here](INSERT LINK) is how to find the IDs of the cortical areas. 
* If data still isn't loading, make sure that the cortical area has actually been activated. The software will not start sending data to granfana unless a neuron actually receives some form of input. 


## Advanced information
https://github.com/feagi/feagi/tree/staging/third_party/grafana