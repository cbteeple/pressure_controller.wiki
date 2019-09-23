## Common usage example:
```console 
# Build your trajectory
python build_traj.py example/setpoint_traj_demo

# Configure the pressure controller with the default profile
python config.py default

# Load the built trajectory onto the controller, and time-stretch by 1.5x
python send_pre_built.py example/setpoint_traj_demo 1.5

# Run the trajectory, with wrapping turned on
python run_pre_built.py 1
```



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
2. `python build_traj.py [traj_profile]`
    * **traj_profile** - name of trajectory you want to build. It can include folders too.

3. The trajectory is built, and a "*.traj*" file is saved in the `traj_built` folder


### Load the pre-built trajectory onto the controller
Send a pressure trajectory

`python send_pre_built.py [traj_profile] [speed_factor]`

* **traj_profile** - name of trajectory you just built
* **speed_factor** - Time-stretch a trajectory (Times are multiplied by this factor)

You must build trajectories from setup files before you can send them. Do not try to create trajectory files yourself.



### Run the current trajectory
Execute the pressure trajectory you just sent

`python run_pre_built.py [wrap]`
