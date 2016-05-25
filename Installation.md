#### Dependencies
If you are using ROS, most dependencies should already be installed. Packages were tested on Ubuntu 14.04 under ROS Indigo, with gcc 4.7 and 4.8 (we are currently resolving some issues that prevent compilation with gcc 4.9 and 5.0).

* **ig_active_reconstruction:** Eigen
* **ig_active_reconstruction_octomap:** Boost, PCL 1.7+, Eigen, Octomap
* **ig_active_reconstruction_ros:** -
*  **example/flying_gazebo_stereo_cam:** Gazebo, stereo_image_proc

To install all of these dependencies as system packages, run:
```
sudo apt-get install ros-indigo-gazebo-ros-pkgs ros-indigo-gazebo-ros-control \
                     ros-indigo-stereo-image-proc ros-indigo-octomap libboost-all-dev \
                     libpcl-1.7-all-dev libeigen3-dev
```

#### ig_active_reconstruction

All packages are written to be compiled using *catkin*, just clone this repository to your catkin workspace:
```
cd catkin_ws/src
git clone https://github.com/uzh-rpg/rpg_ig_active_reconstruction.git
```
And compile:
```
catkin_make
```