First of all, a proper Ubuntu installation and ROS need to be installed to run the TIAGo simulation.

It is recommended to install a fresh Ubuntu distribution, but this can be skipped and returned to if any issues indicate that a fresh installation might be the solution. 

# Set up ROS packages sources
I order to install the required ROS packages, include the following packages to your sources:

```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```

And set up the key to access the sources:

```
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
```

I case of a **gpg:keyserver timed out** error, try the following: 

```
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
```

# Installing ROS packages
To install the required packages, update your system and install the packages:

```bash
sudo apt-get update
sudo apt-get install git python-rosinstall ros-melodic-desktop-full python-catkin-tools ros-melodic-joint-state-controller ros-melodic-twist-mux ros-melodic-ompl ros-melodic-controller-manager ros-melodic-moveit-core ros-melodic-moveit-ros-perception ros-melodic-moveit-ros-move-group ros-melodic-moveit-kinematics ros-melodic-moveit-ros-planning-interface ros-melodic-moveit-simple-controller-manager ros-melodic-moveit-planners-ompl ros-melodic-joy ros-melodic-joy-teleop ros-melodic-teleop-tools ros-melodic-control-toolbox ros-melodic-sound-play ros-melodic-navigation ros-melodic-depthimage-to-laserscan ros-melodic-moveit-commander
```

The append the melodic setup to your **~/.bashrc** file:
```
source /opt/ros/melodic/setup.bash
```