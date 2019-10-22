## Common usage example:
```console 
# Build your trajectory
run build_traj.py example/setpoint_traj_demo

# Configure the pressure controller with the default profile
run config.py default

# Load the built trajectory onto the controller, and speed-stretch by 1.5x
run send_pre_built.py example/setpoint_traj_demo 1.5

# Run the trajectory, with wrapping turned on
run run_pre_built.py 1
```