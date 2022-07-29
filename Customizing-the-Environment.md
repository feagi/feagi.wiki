# Overview
Many of the environmental variables can be configured to enable FEAGI to have system adaptation flexibility.
* [Port Mapping](#Port-Mapping)
* [Volume Mapping](#Volume-Mapping)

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

### Mapping example to load a custom floor design

It is very easy to change the floor design in feagi. You can change the floor design to any PNG file. We have sample floor designs in `feagi/lib/gazebo_maps/`. To use one of the maps in the lib folder, add the following volume mapping into the feagi.yml file under the ors-gazebo heading and change the INSERT_FLOOR_MAP_HERE name in the mapping below with the name of the desired png.
```
volumes:
   - ../lib/gazebo_maps/INSERT_FLOOR_MAP_NAME_HERE.png/:/opt/source-code/freenove_4wd_car_description/models/sdf/Track4.png`