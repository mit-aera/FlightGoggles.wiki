### ROS Topics
The list below gives an overview of the ROS topics published by the core FlightGoggles Simulation Framework ROS nodes.

`/bounding_box_camera/RGB`  
*Message Type*: []()  
*Description*:  
  
`/bounding_box_camera/RGB/compressed`  
*Message Type*: []()  
*Description*:  
  
`/bounding_box_camera/RGB/compressed/parameter_descriptions`  
*Message Type*: []()  
*Description*:  
  
`/bounding_box_camera/RGB/compressed/parameter_updates`  
*Message Type*: []()  
*Description*:  
  
`/bounding_box_camera/RGB/compressedDepth`  
*Message Type*: []()  
*Description*:  
  
`/bounding_box_camera/RGB/compressedDepth/parameter_descriptions`  
*Message Type*: []()  
*Description*:  
  
`/bounding_box_camera/RGB/compressedDepth/parameter_updates`  
*Message Type*: []()  
*Description*:  
  
`/bounding_box_camera/RGB/theora`  
*Message Type*: []()  
*Description*:  
  
`/bounding_box_camera/RGB/theora/parameter_descriptions`  
*Message Type*: []()  
*Description*:  
  
`/bounding_box_camera/RGB/theora/parameter_updates`  
*Message Type*: []()  
*Description*:  
  
`/clicked_point`  
*Message Type*: []()  
*Description*:  
  
`/control_nodes/joy`  
*Message Type*: []()  
*Description*:  
  
`/control_nodes/keyboard/keydown`  
*Message Type*: []()  
*Description*:  
  
`/control_nodes/keyboard/keyup`  
*Message Type*: []()  
*Description*:  
  
`/control_nodes/universal_teleop/controls`  
*Message Type*: []()  
*Description*:  
  
`/control_nodes/universal_teleop/events`  
*Message Type*: []()  
*Description*:  
  
`/diagnostics`  
*Message Type*: []()  
*Description*:  
  
`/initialpose`  
*Message Type*: [geometry_msgs/Pose](https://docs.ros.org/kinetic/api/geometry_msgs/html/msg/Pose.html)  
*Description*: Initial pose at which the dynamics simulation is started, and to which it returns after a reset.  
  
`/move_base_simple/goal`  
*Message Type*: []()  
*Description*:  
  
`/rosout`  
*Message Type*: []()  
*Description*:  
  
`/rosout_agg`  
*Message Type*: []()  
*Description*:  
  
`/tf`  
*Message Type*: []()  
*Description*:  
  
`/tf_static`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/debug/fps`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/left/camera_info`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/left/image_rect_color`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/left/image_rect_color/compressed`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/left/image_rect_color/compressed/parameter_descriptions`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/left/image_rect_color/compressed/parameter_updates`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/left/image_rect_color/compressedDepth`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/left/image_rect_color/compressedDepth/parameter_descriptions`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/left/image_rect_color/compressedDepth/parameter_updates`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/left/image_rect_color/theora`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/left/image_rect_color/theora/parameter_descriptions`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/left/image_rect_color/theora/parameter_updates`  
*Message Type*: []()  
*Description*:  
  
`/uav/camera/left/ir_beacons`  
*Message Type*: []()  
*Description*:  
  
`/uav/collision`  
*Message Type*: [std_msgs/Empty](https://docs.ros.org/kinetic/api/std_msgs/html/msg/Empty.html)  
*Description*: Publication on this topic indicates the vehicle is in collision and will reset the dynamics state.  
  
`/uav/input/land`  
*Message Type*: [std_msgs/Empty](https://docs.ros.org/kinetic/api/std_msgs/html/msg/Empty.html)  
*Description*: Not implemented  
  
`/uav/input/rateThrust`  
*Message Type*: [mav_msgs/RateThrust](https://docs.ros.org/kinetic/api/mav_msgs/html/msg/RateThrust.html)  
*Description*: Angular rate and thrust commands for the low-level PID controller. Roll-, pitch-, yaw-rate around body axes, and total (collective)   thrust. Only the z-component of the thrust vector is used.   
  
`/uav/input/reset`  
*Message Type*: [std_msgs/Empty](https://docs.ros.org/kinetic/api/std_msgs/html/msg/Empty.html)  
*Description*: Not implemented  
  
`/uav/input/takeoff`  
*Message Type*: [std_msgs/Empty](https://docs.ros.org/kinetic/api/std_msgs/html/msg/Empty.html)  
*Description*: Not implemented  
  
`/uav/sensors/imu`  
*Message Type*: [sensor_msgs/Imu](https://docs.ros.org/kinetic/api/sensor_msgs/html/msg/Imu.html)  
*Description*: Noisy accelerometer (linear acceleration) and gyroscope (angular velocity) measurements in body-fixed reference frame.  