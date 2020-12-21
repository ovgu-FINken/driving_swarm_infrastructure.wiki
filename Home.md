Welcome to the driving_swarm_infrastructure wiki!

Installing dependencies:
* install the package libasio-dev
* install the repos with vcs import to a separate folder
* install dependencies with `rosdep install --from-paths src --ignore-src -y`
* build the dependencies
* install the repo and build


Start with the following launch file:

```ros2 launch robot_spawner_pkg multi_robot.launch.py```
This should start the simulation and three robots, performing random walk.

With `simulator:=gzserver` you can run gazebo without the gui.
With `behaviour:=False` you can start the robots without the controller. The idea behind this option is to include multi_robot_launch in your own package with the argument, this way you only have to start your own controllers in your launch-file.