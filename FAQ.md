### FAQ

**Q. What is the co-ordinate system of the drone?**  
The simulated drone uses a X-Forward, Y-Left and Z-Up or NWU system of reference. 

**Q. Is the camera calibration available?**
The camera calibration is published under `/uav/camera/left/camera_info`. 

**Q. Is there support for 18.04 LTS and ROS Melodic?**  
Since all of our testing involved Ubuntu 16.04 and ROS Kinetic, we do not officially support using Ubuntu 18.04 and ROS Melodic but users have been [able to use FG with ROS Melodic and Ubuntu 18.04](https://github.com/mit-fast/FlightGoggles/issues/30)

**Q. What are the minimum requirements to run FlightGoggles locally?**  
At the moment, FlightGoggles requires ~`3.4GB` of VRAM and has the same underlying requirements as the [Vulkan rendering API]( https://en.wikipedia.org/wiki/Vulkan_(API) ). 

**Q. I am having trouble receiving images from FG while using AWS.**   
Your computer is likely assigned a local IP address behind a NAT. Please follow the instructions from [here](https://answers.ros.org/question/11045/how-to-set-up-vpn-between-ros-machines/) to setup VPN. 

**Q. Why does the simulator run very slow with `use_sim_time` parameter set to `true`?**  
FlightGoggles is similar to the Gazebo simulator in that it can scale the ROS clock down if the simulation is running slowly. Thus, your autonomous algorithms will see a constant 60Hz camera in `sim time` and should experience accurate drone dynamics as long as the camera renderer is able to run ([see ROS clock documentation](http://wiki.ros.org/Clock)).   

**Q. Does FlightGoggles currently support Stereo?**  
Yes! Simply pass `render_stereo:=true` to the FlightGoggles launch file. **Note:** as of `v2.0.2` the combined vertical resolution of the two stereo cameras must not be greater than the vertical resolution of the largest monitor attached to your computer. In other words, you must have a monitor with `>=1536` vertical resolution to render stereo at the default camera resolution. A current workaround is to [decrease the default camera resolution](https://github.com/mit-fast/FlightGoggles/blob/master/flightgoggles_ros_bridge/src/Common/jsonMessageSpec.hpp#L65), attach a high resolution "dummy" monitor, or rotate or attach a vertical display to your rendering computer. 

As an explanation for the current restriction, FlightGoggles uses the GPU backbuffer for storing rendered images. However, the size of this buffer is limited by the screen resolution. Thus, concatenated images cannot be larger than the size of the GPU backbuffer. This issue will be patched in a later release.

**Q. Is there an easy way to reset the simulation to its intial state without having to restart FlightGoggles?**

Yes, you can reset the dynamics by publishing an empty message `std_msgs/Empty` to the ropic `/uav/collision`. E.g. from a terminal using the command:
`rostopic pub /uav/collision std_msgs/Empty`
Note that there is a timeout after each reset, during which the drone cannot go to armed state (similar to when the simulation is initialized and no thrust commands have been given yet). The timeout is set to 0.1 seconds by default, but you can change this in `src/FlightGoggles/flightgoggles/config/drone/drone.yaml` where the parameter is listed as `reset_timeout`.

**Q. FlightGoggles crashes on startup or on scene load.**

So far, we have seen 2 reasons for crashes on startup: 
1. Insufficient VRAM (< 2.1GB).
    - Solved by upgrading GPU or switching to AWS rendering.
2. Vulkan renderer choosing wrong GPU.
    - Diagnosable by checking line in player.log similar to `Vulkan renderer=[GeForce GTX 750 Ti] id=[1380].` 
    - If the listed GPU is not your desired GPU, set the environment variable `VK_ICD_FILENAMES` to `/usr/share/vulkan/icd.d/nvidia_icd.json` as described [here](https://wiki.archlinux.org/index.php/Vulkan). See issue [#28](https://github.com/mit-fast/FlightGoggles/issues/28) for more detail.