To get you started we provide the **flying_gazebo_stereo_cam** example. Note that we provide a Stanford bunny Gazebo model file which you can use to get started. Off course you can also use any other Gazebo model and put it in front of the stereo camera in Gazebo.

To use our model, either copy the "bunny" folder (which contains the collada file, texture and Gazebo model definition) to ~/.gazebo/models, or add its directory to your GAZEBO_MODEL_PATH environmental variable with e.g.:
```
export GAZEBO_MODEL_PATH=$HOME/catkin_ws/src/rpg_ig_active_reconstruction/example/flying_gazebo_stereo_cam/model:$GAZEBO_MODEL_PATH
```

If everything compiled, run the following in four different terminals to start the reconstruction procedure:
* **roslaunch flying_gazebo_stereo_cam robot_interface.launch**  
Launches Gazebo and loads the bunny (if you put it in the models folder), starts a viewspace model and a robot interface ROS node offering their services to other ig_active_reconstruction components
* **roslaunch flying_gazebo_stereo_cam flying_gazebo_stereo_cam.launch**
Launches the node that spawns the stereo camera (You should see two small boxes pointing at the origin) in Gazebo. This needs to be started after robot_interface.
* **roslaunch ig_active_reconstruction_octomap octomap_world_representation.launch**  
Launches a world representation ROS node using Octomap as a container and offering information gain calculation capabilities.
* **roslaunch ig_active_reconstruction_ros	basic_view_planner.launch**  
Launches a basic view planner node with a simple command line user interface that allows you to start, pause and stop the procedure.  **To start the demo, press 'g' and then 'Enter' in this terminal.**

Play around with the parameters in the different launch files to see what effect they have.
