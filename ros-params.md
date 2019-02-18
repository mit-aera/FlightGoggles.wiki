### ROS Parameters
The list below gives an overview of the ROS parameters used by the core FlightGoggles Simulation Framework ROS nodes.

#### /bounding_box_camera

#### /control_nodes

#### /uav/camera

#### /uav/flightgoggles_imu
`accelerometer_variance`  
Additive noise variance of accelerometer measurements in m^2/s^4.  
  
`gyroscope_variance`  
Additive noise variance of gyroscope measurements in rad^2/s^2.  
  
#### /uav/flightgoggles_lpf
`gain_p`  
Angular rate second-order low-pass-filter gain.  

`gain_q`  
Angular rate second-order low-pass-filter gain.  

#### /uav/flightgoggles_pid
`gain_p_roll`  
Angular-rate-tracking PID controller gain.  

`gain_i_roll`  
Angular-rate-tracking PID controller gain.  

`gain_d_roll`  
Angular-rate-tracking PID controller gain.  

`gain_p_pitch`  
Angular-rate-tracking PID controller gain.  

`gain_i_pitch`  
Angular-rate-tracking PID controller gain.  

`gain_d_pitch`  
Angular-rate-tracking PID controller gain.  

`gain_p_yaw`  
Angular-rate-tracking PID controller gain.  

`gain_i_yaw`  
Angular-rate-tracking PID controller gain.  

`gain_d_yaw`  
Angular-rate-tracking PID controller gain.  

`int_bound_roll`  
Angular-rate-tracking PID controller integration bound.  

`int_bound_pitch`  
Angular-rate-tracking PID controller integration bound.  

`int_bound_yaw`  
Angular-rate-tracking PID controller integration bound.  


#### /uav/flightgoggles_ros_bridge

#### /uav/flightgoggles_uav_dynamics
`init_pose`  
Initial condition of the quadcopter dynamics.  

`clockscale`  
Manual scaling of simulation time with regard to wall time.  

`ignore_collisions`  
Determines whether collisions will reset the simulation.  

`vehicle_mass`  
In kg.  

`vehicle_inertia_xx`  
In kg m^2.  

`vehicle_inertia_yy`  
In kg m^2.  

`vehicle_inertia_zz`  
In kg m^2.  

`max_prop_speed`  
In rad/s.  

`moment_arm`  
Moment arm from motor position to vehicle center of gravity in m. This value for both the vehicle x-axis and y-axis.  

`motor_time_constant`  
Time constant used for modeling motor dynamics as first-order lag in s.  

`thrust_coefficient`  
Propeller thrust coefficient in N/(rad/s)^2.  

`torque_coefficient`  
Propeller torque coefficient in Nm/(rad/s)^2.   

`drag_coefficient`  
Vehicle drag coefficient in N/(m/s)^2.  

`angular_process_noise`  
Autocorrelation of process noise applied to vehicle angular accelerations in rad^2/s^2.  

`linear_process_noise`  
Autocorrelation of process noise applied to vehicle linear accelerations in m^2/s^3.    

`reset_timeout`  
Simulation timeout after reset during which the dynamics simulation ignores control inputs and remains in initial condition in s.  


#### /use_sim_time