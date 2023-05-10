# Overview
* [Accessing the APIs](#Accessing-the-APIs)
* [Using the APIs](#How-to-Use-the-APIs)
* API documentation

# Accessing the APIs
The FEAGI APIs can be accessed in two ways:
1. [From the GUI](#Accessing-APIs-from-the-GUI)
2. [From a Browser](#Accessing-APIs-from-a-Browser)

## Accessing APIs from the GUI
1. Launch FEAGI by running the `docker compose -f feagi.yml up -d`
2. When the launch screen loads, you should see text saying API DOCS in the upper right hand corner of the window on the blue toolbar. 
![API DOCS on Toolbar](https://user-images.githubusercontent.com/52722031/177587789-3f93f4af-b806-48a2-addb-7e6892f39191.png)
3. When you click on the API DOCS, a second tab will load with all of the APIs and the corresponding documentation.

## Accessing APIs from a Browser
1.  Launch FEAGI by running the `docker compose -f feagi.yml up -d`
2. Once you launch FEAGI, open a browser and navigate to http://localhost:8000/docs.  
**NOTE**: If you changed your port mappings during deployment, you will need to use the port you specified in the feagi section of the feagi.yml file. 

# How to Use the APIs
Once you load the API DOCs you will land on the following page.  

![Screen Shot 2022-07-06 at 1 25 48 PM](https://user-images.githubusercontent.com/52722031/177608577-b4d606c9-5f2f-4d3f-bb15-498c7383d3b2.png)

1. The API DOCS have the built in ability to use the APIs. To use an APIs, click on the API you would like to use.
2. Once you click on the API, you will see a short message describing the purpose of the API and if a body is required, you will see a template for formatting. 
![Try it out API screenshot](https://user-images.githubusercontent.com/52722031/177609723-3fb6f9cb-0560-49fc-9a62-a57093377751.png)

3. Click try it out and add a body or upload a file if applicable.
![Try it out API screenshot](https://user-images.githubusercontent.com/52722031/177609879-c4db209e-25be-40df-906a-a1c7e8f2929a.png)

4. Click execute
![Execute API Screenshot](https://user-images.githubusercontent.com/52722031/177610171-cb01b71c-8abc-4e01-b8cb-036afd0a5781.png)

5. Ensure the API call was successful. If you used a GET API you will see the information you are intending to retrieve in the response body.

# Usage for specific APIs
* [Cortical Connectome Visualization](https://github.com/feagi/feagi/wiki/Visualizing-Connections)
* [Brain Activity Monitoring](https://github.com/feagi/feagi/wiki/Grafana)
  * Membrane Potential
  * Post-synaptic potential
* Introductory Tutorial
  * How to upload and download a genome
* Simulation Protocols
* Shock Protocols

# Notes
* The APIs for FEAGI can be used at any point after launching the GUI, although most of the APIs such as download genome, will not be functional until you load a genome. 
* Due to complex syntax for some of the APIs, we recommend creating a [postman collection](https://www.postman.com). Postman is a tool that simplifies using and creating APIs. As more tutorials are created, we will have postman collections that correspond with each tutorial where relevant.