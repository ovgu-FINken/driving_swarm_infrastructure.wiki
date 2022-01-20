A gazebo world contains one or many models. By default there are already other things included (physics, light, ...). You'll need to create a model first and then save your world.

1. Open the terminal and start gazebo: `$ gazebo`

2. Create your models / world:
    * inserting the simple building blocks on the top bar
    * inserting models from your computer or the gazebo database
    * build walls etc. using the Building Editor (see menu/Edit/Building Editor)
    * editing models using the Edit/Model Editor (see menu/Edit/Model Editor)

    See [this tutorial](http://gazebosim.org/tutorials?tut=build_world) for further information. 
    If you created a new model, save the **model** with a descriptive _Model Name_ and use the following path for the _Location_:  `~/.../driving_swarm_infrastructure/src/driving_swarm_bringup/models/` and exit the Building or Model Editor. 

3. Save your **world** as <my_world>.world in `~/.../driving_swarm_infrastructure/src/driving_swarm_bringup/worlds/`.

4. You'll need a robot to move around to record a map: Reopen the world file in a text editor, insert the following lines (before </world> </sdf>), save and close:
``` 
    <include>
      <pose>-0.001 0.0 0 0 -0 0</pose>
      <uri>model://turtlebot3_burger</uri>
    </include>
``` 

5. Build the driving_swarm_bringup package or your whole workspace.

6. Run 
```
$ ros2 launch map_creation_pkg any_world_single_robot.launch.py model_file:=<absolute path to your .world file>
```

7. As described in [this tutorial](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam/) run the following commands in different terminals:
```
`$ ros2 launch turtlebot3_cartographer cartographer.launch.py`
`$ ros2 run turtlebot3_teleop teleop_keyboard`
``` 

6. Make sure to observe the simulation and the cartographer's output while steering the robot with your keyboard (you need to click into the terminal where the teleop package is running!)

7. When the map is complete, save your map by running 
`$ ros2 run nav2_map_server map_saver_cli -f ~/.../driving_swarm_infrastructure/src/driving_swarm_bringup/maps/my_world` with your world's name and the complete absolute directory to the workspace.

8. Reopen your world-file (see 3.) and delete the following lines:
`  <include>`
   `<pose>-0.3 0.0 0 0 -0 0</pose>`
   `<uri>model://turtlebot3_burger</uri>`
  `</include>`
