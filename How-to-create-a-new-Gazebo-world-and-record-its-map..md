1. Open the terminal and start gazebo: `$ gazebo`

2. Create your world using [this tutorial](http://gazebosim.org/tutorials?tut=build_world) (with right click you can enter the model editor). Save the model with a descriptive _Model Name_ and use the following path for the _Location_:  `~/.../driving_swarm_infrastructure/src/driving_swarm_bringup/models/` .

3. The file you just saved is actually just a **model**, not yet a world. To make it available as a world for robots, create a file called '<Model_Name>.world' in `~/.../driving_swarm_infrastructure/src/driving_swarm_bringup/worlds/` . Paste the following text into the file, and insert your world's and model's name: 

<?xml version="1.0"?>
<sdf version='1.6'>

  <!-- Insert your world's name here -->
  <world name='default'>

    <include>
      <uri>model://ground_plane</uri>
    </include>

    <include>
      <uri>model://sun</uri>
    </include>

    <scene>
      <ambient>0.4 0.4 0.4 1</ambient>
      <background>0.7 0.7 0.7 1</background>
      <shadows>true</shadows>
    </scene>

    <gui fullscreen='0'>
      <camera name='user_camera'>
        <pose>0.8 0.0 12.0 0 1.5708 0</pose>
        <view_controller>orbit</view_controller>
        <projection_type>perspective</projection_type>
      </camera>
    </gui>

    <physics type="ode">
      <real_time_update_rate>1000.0</real_time_update_rate>
      <max_step_size>0.002</max_step_size>
      <real_time_factor>1</real_time_factor>
      <ode>
        <solver>
          <type>quick</type>
          <iters>150</iters>
          <precon_iters>0</precon_iters>
          <sor>1.400000</sor>
          <use_dynamic_moi_rescaling>1</use_dynamic_moi_rescaling>
        </solver>
        <constraints>
          <cfm>0.00001</cfm>
          <erp>0.2</erp>
          <contact_max_correcting_vel>2000.000000</contact_max_correcting_vel>
          <contact_surface_layer>0.01000</contact_surface_layer>
        </constraints>
      </ode>
    </physics>

    <!-- Insert your model's name here -->
    <include>
      <uri>model://my_model</uri>
    </include>

    <!-- This robot is just for recording the map later, you should delete it afterwards.
     Choose a pose for the robot that won't end up in another world's object -->
    <include>
      <pose>-0.001 0.0 0 0 -0 0</pose>
      <uri>model://turtlebot3_burger</uri>
    </include>

  </world>
</sdf>

3. Build the driving_swarm_bringup package or your whole workspace.

4. Run `$ ros2 launch map_creation_pkg any_world_single_robot.launch.py model_file:=<absolute path to your .world file>`

5. As described in [this tutorial](https://emanual.robotis.com/docs/en/platform/turtlebot3/slam/) run the following commands in different terminals:
`$ ros2 launch turtlebot3_cartographer cartographer.launch.py`
`$ ros2 run turtlebot3_teleop teleop_keyboard`

6. Make sure to observe the simulation and the cartographer's output while steering the robot with your keyboard (you need to click into the terminal where the teleop package is running!)

7. When the map is complete, save your map by running 
`$ ros2 run nav2_map_server map_saver_cli -f ~/.../driving_swarm_infrastructure/src/driving_swarm_bringup/maps/my_world` with your world's name and the complete absolute directory to the workspace.

8. Reopen your world-file (see 3.) and delete the following lines:
`  <include>`
   `<pose>-0.3 0.0 0 0 -0 0</pose>`
   `<uri>model://turtlebot3_burger</uri>`
  `</include>`
