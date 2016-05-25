ig_active_reconstruction is a set of catkin packages for **information gain based active reconstruction** as presented in the paper

*An Information Gain Formulation for Active Volumetric 3D Reconstruction*  
S. Isler, R. Sabzevari, J. Delmerico and D. Scaramuzza (ICRA 2016)  
[Paper: http://rpg.ifi.uzh.ch/docs/ICRA16_Isler.pdf](http://rpg.ifi.uzh.ch/docs/ICRA16_Isler.pdf)  
[Video (Youtube)](https://www.youtube.com/watch?v=ZcJcsoGGqbA&feature=youtu.be) 

The following functionality can be found in the different packages:
* **ig_active_reconstruction** ROS-independent library providing interface definitions and classes commonly used such as *View*, *ViewSpace* as well as, e.g., a simple view planner implementation and utility calculator.
* **ig_active_reconstruction_octomap** ROS-independent interface templates to the [Octomap library](https://octomap.github.io/), templated on the tree type; input class templates e.g. for different [PCL inputs](http://pointclouds.org/); bindings to ig_active_reconstruction that use Octomap as container in a world representation module; ROS bindings and an example of a running world representation ROS node. 
* **ig_active_reconstruction_ros** Interfaces for ROS and ig_active_reconstruction with which any class that inherits from the communication interfaces in ig_active_reconstruction can communicate with other modules that do the same using ROS; conversion between ROS messages and ig_active_reconstruction types
* **example/flying_gazebo_stereo_cam** Example for how to use above classes to control a robot: A free-flying stereo camera for the Gazebo simulation environment and a controller for it that implements a robot interface as defined in ig_active_reconstruction, incl. the ROS binding from ig_active_reconstruction_ros.
