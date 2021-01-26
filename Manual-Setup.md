# Manual Setup

## Resources

The main resources to follow for installing [ROS2 foxy fitzroy](https://index.ros.org/doc/ros2/Installation/Foxy/) and the [Turtlebot 3 packages.](https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/).

When installing the packages, we recommend the following directory structure:
```
$HOME/ros # for everything ros
$HOME/ros/essentials # for all code installed from source (with vcs import), the source should be checked out into the src directory of this workspace
$HOME/ros/driving_swarm_infrastructure # for the driving swarm infrastructure workspace
$HOME/ros/your_project # for your own code

```

You can find an up-to date .repos file in the driving_swarm_infrastructure repository.
In theory you can check out the driving swarm infrastructure package, then install the source-code dependencies with `vcs import`, then install all dependencies with rosdep install.