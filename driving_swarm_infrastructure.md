# Setup

## Dependencies

- Install the package libasio-dev
- Install the repos with `cat *.repos | vcs import` to a separate folder
- Install dependencies with `rosdep install --from-paths src --ignore-src -y`
- Build the dependencies with `colcon build`
- Install the repo (e.g. `git clone` or also `vcs import`) and build with `colcon build`

## Quickstart

Start with the following launch file:
```
ros2 launch robot_spawner_pkg multi_robot.launch.py
```
This should start the simulation and three robots, performing random walk.

- With `--ros-args -p simulator:=gzserver` you can run gazebo without the gui.
- With `--ros-args -p behaviour:=False` you can start the robots without the controller.

The idea behind this option is to include `multi_robot_launch` in your own package with the argument, this way you only have to start your own controllers in your launch-file.