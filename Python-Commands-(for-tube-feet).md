## Common usage example:
```console 
# Build your trajectory
run build_traj.py example/setpoint_traj_demo

# Configure the pressure controller with the "tube feet" profile. 
#   This step only needs to be run when you are updating parameters.
#   The last profile to be configured is always loaded on startup
run config.py tube_feet

# Run the built trajectory onto the controller,
#    and speed-stretch by 1.5x, with wrapping turned on
run run_send_pre_built.py example/setpoint_traj_demo 1.5 1

```

See [Python Top-Level Documentation](https://github.com/cbteeple/pressure_controller/wiki/Python-Interface-(Top-Level)) for more details about how this all works