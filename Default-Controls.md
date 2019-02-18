### Default Controls

For human teleoperation, a Logitech F310 controller or normal QWERTY keyboard can be used. Any of the two methods can 
be used using the following roslaunch command:
```bash
roslaunch flightgoggles teleopExample.launch
```

To use a keyboard for teleoperation, the keyboard controller window (see figure below) must be focused. 
`spacebar` must be held to enable keyboard control. Similar to Mode 2 RC Controllers, left hand `ASDW` keys control thrust
and yaw rate. The right hand `JKLI` keys control roll and pitch rate. 

![](Images/keyboard_controller.png)

For joystick control, the joystick mode switch should be in mode `D`. To enabled joystick control, `LT` should be held.
Similar to Mode 2 RC Controllers, the left hand joystick controls thrust
and yaw rate. The right hand joystick controls roll and pitch rate. 

**Note:** Collisions reset the simulator to its initial condition. There is a timeout after resetting, for example to make sure that any running algorithms are aware of the reset. The timeout is set to 0.1 seconds by default, but can be changed in `src/FlightGoggles/flightgoggles/config/drone/drone.yaml` where the parameter is listed as `reset_timeout`. A manual reset can be invoked by publishing an empty message `std_msgs/Empty` to the ropic `/uav/collision`.

To fly around without colliders enabled for the purpose of exploring the environment, colliders can be disabled by setting `ignore_collisions` to true in the launch file or passing it as an argument to the launch file without editing the launch file. E.g.`roslaunch flightgoggles teleopExample.launch ignore_collisions:=1`.