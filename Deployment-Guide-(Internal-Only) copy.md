# Introduction
The framework is known to run stably on OS X, Windows and Ubuntu, with deployment support for more operating systems (Windows, etc.) anticipated in the future, if needed. Users may extensively configure the framework according to their preferences by editing the various parameters in the `/src/feagi_configuration.ini` file. It is important that configuration parameters representing a path to a file or directory relevant to FEAGI execution be updated to accurately reflect the user's local environment (see `InitData` parameters in `feagi_configuration.ini`).

# Requirements
## System Requirements
* Free storage:  ??GB
* Memory:        ??GB
* CPU:           ?? 

## Supported Operating Systems
* **macOS**: High Sierra (10.13)
* **Windows**: 10
* **Linux**: Ubuntu (18.04)

## Development Environment Requirements
* **Docker**: Desktop 4.7.1+, Engine 20.10.14+, Compose v2.4.1+
* **Python**: 3.7+
* **Git**:    ?

# System Configuration
## SSH Configuration
The use of private repositories on the GitHub Neuraville space would require SSH configuration.


1. Set your github account [Generating a new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key)
2. Run `git config --global core.autocrlf input` followed by:



    ### macOS
    `ssh-add` 

    ### Windows
    `
    ssh-agent bash
    ssh-add
    `

# Obtain Code
## Clone the repo
    git clone git@github.com:Neuraville/feagi.git

## Application Configuration (Optional)
Many of the environmental variables can be configured to enable FEAGI to have system adaptation flexibility. 

### Port mapping
Port mapping is done in two different files:
* /src/feagi_configruation.ini
* /docker/feagi.yml

feagi_configuration defines lower-level port mapping for FEAGI independent of the docker containers influence.
feagi.yml defines the port mapping as a wrapper above the FEAGI internal settings and would be the first place to make adjustments if there is a port conflict on the system.

### Volume mapping
Volume mapping is used as part of the .yml container deployment recipes to help you overwrite files where the most notable one is the genome. Depending on the application, the volume mapping needs to be place under the proper section withing the .yml file.
    
Default mapping shipped with FEAGI:

```
feagi:
    volumes:
  - ../src/evo/static_genome.py:/opt/source-code/feagi/src/evo/static_genome.py
  - ../src/feagi_configuration.ini:/opt/source-code/feagi/src/feagi_configuration.ini
```


Mapping example to load custom genome and custom environment:
```
 ros-gazebo:
    volumes:
      - /your/local/path/smart-car/simulation/freenove_smart_car.sdf:/opt/source-code/freenove_4wd_car_description/models/sdf/freenove_smart_car.sdf
      - /your/local/path/smart-car/simulation/meshes:/opt/source-code/freenove_4wd_car_description/models/sdf/meshes  
 
 
feagi:
    volumes:
  - /your/local/path/smart-car/genome/custom_genome.py:/opt/source-code/feagi/src/evo/static_genome.py
  - ../src/feagi_configuration.ini:/opt/source-code/feagi/src/feagi_configuration.ini
```

Mapping Example to Change the Picture on the floor of the gazebo environment

```
ros-gazebo:
    volumes:
        - ../your/local/path/gazebo/smart_car/freenove_4wd_car_description/models/sdf/NewTrack.png:/opt/source-code/feagi/third_party/gazebo/smart_car/freenove_4wd_car_description/models/sdf/Track4.png
```

## Build
1. Before building, enter the docker folder in the local feagi repository.
2. To build, run the following command 

` docker compose -f feagi.yml -f feagi.private.yml build --build-arg REPO=git@github.com:Neuraville/feagi.git --build-arg BRANCH=<branch-name> `

## Run
`
docker compose -f feagi.yml -f feagi.private.yml up
`

## Re-Run
`
docker compose -f feagi.yml -f feagi.private.yml down
`

`
docker compose -f feagi.yml -f feagi.private.yml up
`



## Troubleshoot
Error:
`
 => ERROR [docker_gui  4/17] RUN --mount=type=ssh git clone git@github.com:Neuraville/feagi.git /opt/source-code/feagi  
`
Solution:





