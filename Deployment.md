# Overview
* [Requirements](#Requirements)
  * [Minimum System Requirements](#Minimum-System-Requirements)
  * [Supported Operating Systems](#Supported-Operating-Systems)
  * [Dependencies](#Dependencies)
* [Deployment](#Deployment)
* [Troubleshooting](#Troubleshooting)


# Introduction
The Framework for Artificial General Intelligence (FEAGI) platform consists of core components known as FEAGI-core that is at large a Python package and is responsible for the creation, development, and operation of the artificial brain processes. FEAGI leverages many open-source libraries as part of its ecosystem to provide data visualization, data analytics, 3D simulation, and robot integration 
capabilities. All the needed software packages are containerized to provided a simple method to deploy the software using Docker. This document describes system requirements and the steps to deploy FEAGI platform. 

# Requirements
### Minimum System Requirements
* Free storage:  5 GB
* Memory:        16 GB
* CPU:           4 Cores

### Supported Operating Systems
* **macOS**: Montery (12.3.1) or newest (Apple Silicon and Intel chips)
* **Windows**: 10 or newest
* **Linux**: Ubuntu (18.04) or newest


# Deployment Options

<details>
  <summary>Deploy as a Docker container</summary>

### Dependencies
Click on each dependency for installation instructions
* **[Docker](https://docs.docker.com/get-docker/)**: Desktop 4.7.1+, Engine 20.10.14+, Compose v2.4.1+

## 1. Clone the repository to your machine
* To open the CLI, follow the instructions for your operating system below:
  - Windows: Press `Windows Key` + R, then type "CMD"
  - Linux: ALT + CTRL + T
  - Mac: COMMAND + SPACEBAR then type "terminal"
* Run the command `git clone https://github.com/feagi/feagi.git`

## 2. Launch Docker Desktop
**MAC OR WINDOWS ONLY:** You will need to open Docker Desktop for Step 3. If Docker is already minimized in the tray, it is considered as already being open. If you do 
not have it installed you can download a free version at https://www.docker.com/products/docker-desktop/. There are multiple ways to launch docker desktop. The easiest is to search for the docker desktop application on your system and open the application. You should see a window that looks like this:  
<img src="https://user-images.githubusercontent.com/52722031/176945282-3fdfc4b7-f82c-4a2b-a8a1-0d6c86ac8acf.png"  width=50% height=50%>

Linux: You can skip this as it's running in background already.


## 3. Run
In the command line/terminal run the following commands:
* `cd feagi/docker`
* `docker compose -f playground.yml up -d`
  * **NOTE:** The `-d` flag prevents the application logs from being displayed. If you want to see 
    the logs, omit the `-d` option.
    * Such as this command: `docker compose -f playground.yml up`
  
## 4. Launch the Brain Visualizer
* To launch the application, open your browser and go to http://localhost:4000. You should see the playground launch page that looks like this:
  
![](https://github.com/feagi/feagi/blob/staging/_static/BV.png)


* Then click on 'Genomes' in the top right corner, and after that, click on 'Default Genome', which looks like this:
![](https://github.com/feagi/feagi/blob/staging/_static/default_and_custom_genome.png)

* You should see Brain Visualizer like this:
![](https://github.com/feagi/feagi/blob/staging/_static/bv2.png)


## 5. Stopping the Application
Because the application is running in the background, please make sure to always make sure to stop the application when done. There are two ways to do this.
1. Run the command `docker compose -f playground.yml down` inside the feagi/docker folder on your 
   local system. You will see logs indicating that the containers have been stopped.

**or**

2. Stop the containers in the docker desktop application. See the orange circle
![](https://github.com/feagi/feagi/blob/staging/_static/stop_docker.png)

# Troubleshooting
This section displays errors that users have encountered when trying to install feagi. If you encounter an error not listed here,  please create an issue and we will do our best to help resolve it. Additionally, if you encounter any errors not listed here and you resolve them yourself, please add them here to help others.

### Errors encountered during building

If you encounter any of the following errors, please ensure that docker desktop is installed, launched, and running. These two errors were created when docker desktop was not yet installed or not launched. To launch docker desktop, follow the instructions listed under [Running Docker Desktop](#3.-Running-Docker-Desktop)
1. `Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get "http://%!F(MISSING)var%!F(MISSING)run%!F(MISSING)docker.sock/v1.24/version": dial unix /var/run/docker.sock: connect: permission denied: driver not connecting`

2. 
![](https://user-images.githubusercontent.com/52722031/176945407-1b7f3770-d0b2-4cf5-bb40-62aa02f907e7.png)


**To confirm docker desktop is running:**
* On Mac:  Clicking on the docker icon in the top right corner of your screen and ensure that you see "Docker Desktop is running" 
![](https://user-images.githubusercontent.com/52722031/176945111-016fbeae-5935-4d72-9ec3-20bba7803ee5.png)

### Errors encountered during running

* If you receive an error indicating you have a port conflict, please follow [these](https://github.com/feagi/feagi/wiki/Customizing-the-Environment#port-mapping) instructions on how to override FEAGI's default port mappings.

</details>

<details>
  <summary>Deploy as a stand-alone python application</summary>

### Dependencies
Click on each dependency for installation instructions
* **[Python](https://www.python.org/downloads/)**: 3.12+
* **[Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)**: Latest

**Note:** In this documentation, we use `python` to refer to Python 3. If your system requires `python3`, use `python3` instead `python` in the commands listed below.

How to run FEAGI core services:

1. Navigate to feagi directory
2. Create a virtual environment:
```
python -m venv venv
```
3. Activate virtual environment
```
source ./venv/bin/activate
```
4. Install requirements
```
pip install -r requirements.txt
```
5. Navigate to /src directory
6. Launch FEAGI
```
python -m main
```
 
Accessing FEAGI REST API:
FEAGI is equipped with a full featured REST API that enables interacting with the platform. 
Open a browser and open http://127.0.0.1:8000/docs to access API documentation.

Running brain visualizer:
FEAGI brain visualizer is build using the Godot Game Engine. If you are running FEAGI as a stand along application, you can launch brain visualizer in the Godot Game Engine environment.

Please visit https://github.com/feagi/brain-visualizer for more details. 


</details>

<details>
  <summary>Deploy as a cloud instant</summary>

### Dependencies
- Access to internet

FEAGI can be deployed as a cloud instant using [Neurorobotics Studio](https://neurorobotics.studio/).

1. Access Neurorobotics Studio at www.neurorobotics.studio
2. Create a new experiment by clicking on "CREATE"
3. Select a desirable embodiment for the artificial brain you are about to create
4. Select a genome as a starting point
5. Launch the experiment. 

By following these steps a FEAGI instance will be created for you and you will be presented with the FEAGI brain visualizer UI. 

</details>

# Troubleshooting section
## Standalone Python Versions
If you prefer to use your own Python version without upgrading, follow this guide to make it work with your version. Click the clipboard icon to copy the requirements, then paste them into the `requirements.txt` file and repeat the installation steps.

<details>
<summary>Python versions dropdown</summary>

### 3.11.x and 3.12.x python
```
pip==24.1.2
numpy==2.0.0
watchdog==4.0.1
pymongo==4.8.0
influxdb_client==1.44.0
psutil==5.8.0
uvicorn==0.17.5
fastapi==0.95.2
pydantic==1.10.17
python-multipart==0.0.5
starlette==0.27.0
requests==2.27.1
lz4==4.3.3
xxhash==3.4.1
pyzmq==26.0.3
zmq==0.0.0
sympy==1.13.3
```
### 3.9.x and 3.10.x python

```
numpy==2.2.0
watchdog==2.1.5
pymongo==3.11.2
influxdb_client==1.18.0
psutil==6.1.0
uvicorn==0.17.5
fastapi==0.75.0
pydantic==1.9.0
python-multipart==0.0.5
starlette==0.17.1
requests==2.27.1
lz4==4.3.3
xxhash==3.4.1
pyzmq==22.3.0
zmq==0.0.0
sympy==1.13.3
```

### 3.8.x python
```
pip==21.2.4
numpy==1.19.5
watchdog==2.1.5
pymongo==3.11.2
influxdb_client==1.18.0
psutil==5.8.0
uvicorn==0.17.5
fastapi==0.75.0
pydantic==1.9.0
python-multipart==0.0.5
starlette==0.17.1
requests==2.27.1
lz4==3.0.2+dfsg
xxhash==3.4.1
pyzmq==22.3.0
zmq==0.0.0
sympy==1.13.3
```
</details>