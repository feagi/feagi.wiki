# Overview
* [Accessing the APIs](#Accessing-the-APIs)
* [Using the APIs](#Using-the-APIs)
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
![Screen Shot 2022-07-06 at 11 32 20 AM](https://user-images.githubusercontent.com/52722031/177588664-23993303-8d37-4cdb-b94a-fe010db4dc17.png)

## Accessing APIs from a Browser
1.  Launch FEAGI by running the `docker compose -f feagi.yml up -d`
2. Once you launch FEAGI, open a browser and navigate to http://localhost:8000/docs. NOTE: If you changed your port mappings during deployment, you will need to use the port you specified in the feagi section of the feagi.yml file. 

# How to Use the APIs
1. The API DOCS have the built in ability to use the APIs. To use the APIS, click on the API you would like to use.
2. Once you click on the API, you will see a short message describing the purpose of the API and if a body is required, you will see a template for formatting. 
3. Click try it out. Add a body or upload a file if applicable.
4. Click execute
5. Ensure the API call was successful. If you used a GET API you will see the information you are intending to retrieve in the response body.


# Notes
* The APIs for FEAGI can be used at any point after launching the GUI, although most of the APIs such as download genome, will not be functional until you load a genome. 
* Due to complex syntax for some of the APIs, we recommend creating a [postman collection](https://www.postman.com). Postman is a tool that simplifies using and creating APIs. As more tutorials are created, we will have postman collections that correspond with each tutorial where relevant.

# Tutorials on specific APIs
* Brain Activity Monitoring 
  * Membrane Potential
  * Post-synaptic potential
* Introductory Tutorial
  * How to upload and download a genome
* Simulation Protocols
* Shock Protocols
