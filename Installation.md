#### Dependencies
If you are using ROS, most dependencies should already be installed. Packages were tested on Ubuntu 14.04 under ROS Indigo and Ubuntu 16.04 with ROS Kinetic. The code should compile with gcc 4.7+. 

* **ig_active_reconstruction:** Eigen
* **ig_active_reconstruction_octomap:** Boost, PCL 1.7+, Eigen, Octomap
* **ig_active_reconstruction_ros:** -
*  **example/flying_gazebo_stereo_cam:** Gazebo, stereo_image_proc

#### Installation for ROS Indigo/Ubuntu 14.04
To install all of these dependencies as system packages, run:
```
sudo apt-get install ros-indigo-gazebo-ros-pkgs ros-indigo-gazebo-ros-control \
                     ros-indigo-stereo-image-proc ros-indigo-octomap libboost-all-dev \
                     libpcl-1.7-all-dev libeigen3-dev
```

All packages are written to be compiled using *catkin* or *catkin_tools*, just clone this repository to your catkin workspace:
```
cd catkin_ws/src
git clone https://github.com/uzh-rpg/rpg_ig_active_reconstruction.git
```
And compile:
```
catkin_make (or catkin build)
```

#### Installation for ROS Kinetic/Ubuntu 16.04
To install all of these dependencies as system packages, run:
```
sudo apt-get install ros-kinetic-gazebo-ros-pkgs ros-kinetic-gazebo-ros-control \
                     ros-kinetic-stereo-image-proc ros-kinetic-octomap libboost-all-dev \
                     libpcl-dev libeigen3-dev
```

All packages are written to be compiled using *catkin* or *catkin_tools*, just clone this repository to your catkin workspace:
```
cd catkin_ws/src
git clone -b kinetic https://github.com/uzh-rpg/rpg_ig_active_reconstruction.git
```
And compile:
```
catkin_make (or catkin build)
```