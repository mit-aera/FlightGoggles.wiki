### ROS Topics
The list below gives an overview of the ROS topics published by the core FlightGoggles Simulation Framework ROS nodes.

`/bounding_box_camera/RGB`  
*Message Type*: [sensor_msgs/Image](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/Image.html)  
*Description*: Raw image superimposed with the detected IR beacons to be used primarily for debug purposes. 
  
`/control_nodes/joy`  
*Message Type*: [sensor_msgs/Joy](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/Joy.html)  
*Description*: Publication from the joystick controller node to be used for teleoperation. 
  
`/control_nodes/keyboard/keydown`  
*Message Type*: [keyboard/Key](https://github.com/lrse/ros-keyboard/blob/master/msg/Key.msg)  
*Description*: Publication from the keyboard controller to be used for teleoperation.  
  
`/control_nodes/keyboard/keyup`  
*Message Type*: [keyboard/Key](https://github.com/lrse/ros-keyboard/blob/master/msg/Key.msg)  
*Description*: Publication from the keyboard controller to be used for teleoperation.
  
`/control_nodes/universal_teleop/controls`  
*Message Type*: [universal_teleop/Control](https://github.com/mit-fast/ros-universal-teleop/blob/master/msg/Control.msg)  
*Description*:  Debug topic for universal_teleop controls muxer. Outputs mapped joystick values after remapping (e.g. "roll: 0.1").
  
`/control_nodes/universal_teleop/events`  
*Message Type*: [universal_teleop/Event](https://github.com/mit-fast/ros-universal-teleop/blob/master/msg/Event.msg)  
*Description*:  Debug topic for universal_teleop controls muxer. Outputs events ("override", "takeoff", etc.) for mapped joystick buttons and keyboard strokes.
  
`/tf`  
*Message Type*: [tfMessage](http://docs.ros.org/kinetic/api/tf/html/msg/tfMessage.html)  
*Description*:  This topic contains the transformations that are published by nodes that interface/ simulate sensors. Documentation for querying this the transformations can be found [here](http://wiki.ros.org/tf).
  
`/tf_static`  
*Message Type*: [tfMessage](http://docs.ros.org/kinetic/api/tf/html/msg/tfMessage.html)  
*Description*: This topic contains the published static transforms, i.e transformations between frames that are expected to remain constant (rigidly attached).
  
`/uav/camera/debug/fps`  
*Message Type*: [std_msgs/Float32](http://docs.ros.org/api/std_msgs/html/msg/Float32.html)  
*Description*: Float message that outputs the actual frame rate of the camera in wall time. This is used for debug and clock scaling when `\use_sim_time` is set.
  
`/uav/camera/left/camera_info`  
*Message Type*: [sensor_msgs/CameraInfo](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/CameraInfo.html)  
*Description*: Contains the camera calibration information for the left camera. 
  
`/uav/camera/left/image_rect_color`  
*Message Type*: [sensor_msgs/Image](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/Image.html)  
*Description*:  Contains the raw image color image from the left camera.
    
`/uav/camera/left/ir_beacons`  
*Message Type*: [flightgoggles/IRMarkerArray](https://github.com/mit-fast/FlightGoggles/blob/master/flightgoggles/msg/IRMarkerArray.msg)  
*Description*:  Contains the IR Marker detections in the image space of the left camera.

`/uav/camera/right/camera_info`  
*Message Type*: [sensor_msgs/CameraInfo](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/CameraInfo.html)  
*Description*: Contains the camera calibration information for the right camera. 
  
`/uav/camera/right/image_rect_color`  
*Message Type*: [sensor_msgs/Image](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/Image.html)  
*Description*:  Contains the raw image color image from the right camera.
  
`/uav/collision`  
*Message Type*: [std_msgs/Empty](https://docs.ros.org/kinetic/api/std_msgs/html/msg/Empty.html)  
*Description*: Publication on this topic indicates the vehicle is in collision and will reset the dynamics state if the parameter `ignore_collisions` is set to false.  
  
`/uav/input/land`  
*Message Type*: [std_msgs/Empty](https://docs.ros.org/kinetic/api/std_msgs/html/msg/Empty.html)  
*Description*: Not implemented  
  
`/uav/input/rateThrust`  
*Message Type*: [mav_msgs/RateThrust](https://docs.ros.org/kinetic/api/mav_msgs/html/msg/RateThrust.html)  
*Description*: Angular rate and thrust command inputs for the low-level PID controller. Roll-, pitch-, yaw-rate around body axes, and total (collective) thrust. Only the z-component of the thrust vector is used.   

`/uav/input/motorspeed`  
*Message Type*: [mav_msgs/Actuators](https://docs.ros.org/kinetic/api/mav_msgs/html/msg/Actuators.html)  
*Description*: Angular velocity command inputs for each motor in rad/s.

`/uav/input/reset`  
*Message Type*: [std_msgs/Empty](https://docs.ros.org/kinetic/api/std_msgs/html/msg/Empty.html)  
*Description*: Publish a message to this topic to reset vehicle to its initial condition.  

`/uav/input/arm`  
*Message Type*: [std_msgs/Empty](https://docs.ros.org/kinetic/api/std_msgs/html/msg/Empty.html)  
*Description*: Publish a message to this topic to arm the vehicle, i.e. start vehicle dynamics simulation.  
  
`/uav/input/takeoff`  
*Message Type*: [std_msgs/Empty](https://docs.ros.org/kinetic/api/std_msgs/html/msg/Empty.html)  
*Description*: Not implemented  
  
`/uav/sensors/imu`  
*Message Type*: [sensor_msgs/Imu](https://docs.ros.org/kinetic/api/sensor_msgs/html/msg/Imu.html)  
*Description*: Noisy accelerometer (linear acceleration) and gyroscope (angular velocity) measurements in body-fixed reference frame.

`/uav/sensors/downward_laser_rangefinder`  
*Message Type*: [sensor_msgs/Range](http://docs.ros.org/kinetic/api/sensor_msgs/html/msg/Range.html)  
*Description*: Noisy downward facing range measurement in the body-fixed reference frame.
 