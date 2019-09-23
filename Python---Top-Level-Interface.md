## Configure the pressure controller.
This sets and saves a bunch of settings from a file

1. Create a config file in the `config` folder.
    * Configuration files are "*.yaml*" files with a few specific fields (see examples in the `config` folder)
    * config files must be stored in the `config` folder.
2. `python config.py [config file name]`


## Set Pressure Manually.py
Send a single pressure setpoint

`python set_pressure.py [pressure in psi]`



## Run a pre-built trajectory on the controller

### Build a trajectory
Build a pressure trajectory from a yaml file

1. Create a trajectory setup file in the `traj_setup` folder.
    * Trajectory setup files are "*.yaml*" files with a few specific fields (see examples in the `traj_setup` folder)
    * Trajectory setup files must be stored in the `traj_setup` folder.
2. `python build_traj.py [name of trajectory file]`
3. The trajectory is built, and a "*.traj*" file is saved in the `traj_built` folder


### Execute a pre-built trajectory
Send and execute a pressure trajectory

`python pre_built.py [name of trajectory file]`

You must build trajectories before you can execute them. Do not try to create trajectory files yourself.