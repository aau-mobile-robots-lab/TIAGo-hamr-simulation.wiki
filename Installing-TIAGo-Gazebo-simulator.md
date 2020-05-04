# Installation
To get started with the TIAGo simulator you need to create a workspace. To create this, open a terminal and create an empty repository. You can call this repository whatever you want and place it wherever you want. in this case it is called ***tiago_public_ws***:

```bash
mkdir ~/tiago_public_ws
cd ~/tiago_public_ws
```

Download [this file](https://raw.githubusercontent.com/pal-robotics/tiago_tutorials/kinetic-devel/tiago_public-melodic.rosinstall) and move it to your workspace. To clone the required repositories to your workspace, run the following command in your workspace:

```bash
rosinstall src /opt/ros/melodic tiago_public.rosinstall
``` 
Initiate rosdep to install dependencies:

```bash
sudo rosdep init
rosdep update
```
To make sure your dependencies are installed, run the following command:

```bash
rosdep install --from-paths src --ignore-src --rosdistro melodic --skip-keys="opencv2 opencv2-nonfree pal_laser_filters speed_limit_node sensor_to_cloud hokuyo_node libdw-dev python-graphitesend-pip python-statsd pal_filters pal_vo_server pal_usb_utils pal_pcl pal_pcl_points_throttle_and_filter pal_karto pal_local_joint_control camera_calibration_files pal_startup_msgs pal-orbbec-openni2 dummy_actuators_manager pal_local_planner gravity_compensation_controller current_limit_controller dynamic_footprint dynamixel_cpp tf_lookup opencv3"
```
Now build the workspace:

```bash
source /opt/ros/melodic/setup.bash
catkin build -DCATKIN_ENABLE_TESTING=0
```
# Testing simulation installation
Navigate to your workspace and source it:

```bash
source ./devel/setup.bash
```
The simulation has two different versions of the TIAGo implemented:
* **TIAGo Steel:** in this configuration the end-effector is a parallel gripper
* **TIAGo Titanium:** the wrist has a 6-axis force/torque sensor and the end-effector is the under-actuated 5-finger Hey5 hand.

At this point (mid Covid-19, 2020) Aalborg University has the TIAGo Steel version in the lab, which makes it recommended to use this for simulating to make it as realistic as possible. 

To launch the simulation of the TIAGo **Steel**, run the following command:

```bash
roslaunch tiago_gazebo tiago_gazebo.launch public_sim:=true robot:=steel
```