The general approach of recording a map is described in the [Robotis-e-manual](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam/#save-map).

However, for the Turtlebots in our DrivingSwarm the whole thing needs to be **namespaced**. Hence, the launch files are adjusted and stored in the `driving_swarm_infrastructure/robot_spawner_pkg/launch/` directory. 

1. Choose a robot where the **IP is known to you**. Put it into the arena (or another place you want to record). 

2. To start the **cartographer** for this specific robot, run: <br>
`ros2 launch robot_spawner_pkg cartographer.launch.py`

2. To let the robot **move** around the area you want to record, run: <br>
`ros2 run turtlebot3_teleop teleop_keyboard --ros-args -r __ns:=/robot251`

3. **After** you recorded everything that needs to be recorded, save the map by running: <br>
`ros2 run nav2_map_server map_saver_cli -f ~/map --ros-args -r __ns:=/robot251`
