The general approach of recording a map is described in the [Robotis-e-manual](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam/#save-map).

However, for the Turtlebots in our DrivingSwarm the whole thing needs to be **namespaced**. Hence, the launch files are adjusted and stored in the `driving_swarm_infrastructure/map_creation_pkg/launch/` directory. 

1. Choose a robot where the **IP is known to you** (e.g. 10.61.10.201). Put it into the arena and boot it. 

2. To start the **cartographer** for this specific robot, run: <br>
`ros2 launch map_creation_pkg cartographer_namespaced.launch.py robot_name:=robot201`

3. To let the robot **move** around the arena, run: <br>
`ros2 run turtlebot3_teleop teleop_keyboard --ros-args -r __ns:=/robot201`

4. **After** you recorded everything that needs to be recorded, save the map by running: <br>
`ros2 run nav2_map_server map_saver_cli -f ~/map --ros-args -r __ns:=/robot201`


## Create a gazebo world from the map

To use a given scenario within a simulation, we can create a world file that is used by gazebo.
The first step is to create a 3d-model from the map file.
```
ros2 launch mapfromfile2gazebo.launch.py map_file:=YOURMAP
```

