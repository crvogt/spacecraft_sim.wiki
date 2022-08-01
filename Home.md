# Summary
The purpose of this scenario is to simulate on-orbit interactions between satellites

## Getting Started
The current code has only been tested with Ubuntu 20.04, ROS Noetic, and Gazebo 11. 
### Running an Example
This [example]() allows for the demonstration of the attitude control, visual plugins, and manual manipulator maneuvering.
To launch a scenario, run 
```
roslaunch polysat_launch polysat_sdf.launch
```

### Docker
### Host
## Spacecraft
#### Thrusters
Check the [thrusters](https://github.com/crvogt/spacecraft_sim/wiki/Thrusters) page
#### IMU
Check the [IMJ]() page
### Perception
This sections covers the currently added means by which the model senses the simulated world
#### Cameras
[Camera models]() page
### Worlds
Several worlds exist which contain various scenarios with more on the way. Check the page [here]()
### Control
At the time of writing, only position control exists with details [here]()
### Utils
Currently the `utils` directory contains files that modify the 