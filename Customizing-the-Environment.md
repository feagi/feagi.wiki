# Overview
Many of the environmental variables can be configured to enable FEAGI to have system adaptation flexibility.
* [Port Mapping](#Port-Mapping)
* [Volume Mapping](#Volume-Mapping)
* 

## Port mapping
Port mapping is done in two different files:
* /src/feagi_configruation.ini
* /docker/feagi.yml

feagi_configuration defines lower-level port mapping for FEAGI independent of the docker containers influence.
feagi.yml defines the port mapping as a wrapper above the FEAGI internal settings and would be the first place to make adjustments if there is a port conflict on the system.

## Volume mapping
Volume mapping is used as part of the .yml container deployment recipes to help you overwrite files. Depending on the specific model, the volume mapping needs to be place under the proper section within the `feagi/docker/feagi.yml` file. All files within `feagi/src/` are by default, mapped to the local system, so any changes you make to files within the `feagi/src` directory will not need to be mapped in the feagi.yml file.
   
### Mapping example to load a custom robot sdf and custom environment mesh:
```
 ros-gazebo:
    volumes:
      - /your/local/path/smart-car/simulation/freenove_smart_car.sdf:/opt/source-code/freenove_4wd_car_description/models/sdf/freenove_smart_car.sdf
      - /your/local/path/smart-car/simulation/meshes:/opt/source-code/freenove_4wd_car_description/models/sdf/meshes  
 
```

### Mapping example to load a custom png

`      - ../third_party/gazebo/smart_car/freenove_4wd_car_description/models/sdf/CustomFloorMap.png/:/opt/source-code/freenove_4wd_car_description/models/sdf/Track4.png`