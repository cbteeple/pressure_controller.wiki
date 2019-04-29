## config.py
Configure settings from a file

`python config.py [config file name]`

All configuration files must be "*.yaml*", stored in the "*config*" folder

## setPressure.py
Send a single pressure setpoint

`python setPressure.py [pressure in psi]`

## buildTraj.py
Build a pressure trajectory from a yaml file

`python buildTraj.py [name of trajectory file]`

All trajectory spec files must be "*.yaml*" and stored in the "*trajectories*" folder

## preBuilt.py
Send and execute a pressure trajectory

`python preBuilt.py [name of trajectory file]`

All trajectory spec files must be "*.yaml*" and stored in the "*trajectories*" folder