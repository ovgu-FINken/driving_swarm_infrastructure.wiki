## Preparing Experiments

* __Prerequisite__: code and respective launch files are ready, i.e.:
    * the launch file for your own navigation code
    * [multi_robot.launch.py](https://github.com/ovgu-FINken/driving_swarm_infrastructure/blob/master/src/robot_spawner_pkg/launch/multi_robot.launch.py) for simulated environment, [multi_real_robot_fix_pos.launch.py](https://github.com/ovgu-FINken/driving_swarm_infrastructure/blob/master/src/robot_spawner_pkg/launch/multi_real_robot_fix_pos.launch.py) for real environment (both starting the map server, localisation with amcl and initial pose publisher, rviz, [rosbag recording](#gathering-data))
    * ! Make sure you are familiar with all the required parameters/files you need to pass to the launch files
    * Do a test run and analyze it to see that the process works
    * Real experiments will not behave similar to the simulation (do a test run for real robots)
* Define the __scenarios__ (real and/or simulated world, environment, swarm properties, task)
* For real world experiments: record a __map__ (--> [how to](https://github.com/ovgu-FINken/driving_swarm_infrastructure/wiki/Record-a-map-with-a-real-Turtlebot3))
* For simulation world experiments: convert this map to a __gazebo__ world (with [map2gazebo](https://github.com/ovgu-FINken/driving_swarm_infrastructure/blob/master/src/map2gazebo/launch/mapfromfile2gazebo.launch.py))
* Equip all robots with fully charged __batteries__, and equip all charging stations with the uncharged batteries


## Gathering data with rosbag2

* In order to gather data you will need the tool [rosbag2](https://docs.ros.org/en/foxy/Tutorials/Ros2bag/Recording-And-Playing-Back-Data.html) 
* This tool needs a configuration, stating which __topics__ are to be recorded
    * if you use the multi_(real)_robot launch file, set the 'rosbag_topics_file' like in [this example](https://github.com/ovgu-FINken/driving_swarm_infrastructure/blob/master/src/robot_spawner_pkg/params/rosbag_topics_flocking.yaml)
* Pay attention to the __qos-profile__ the topic has -- this could require [overriding](https://docs.ros.org/en/foxy/Tutorials/Ros2bag/Overriding-QoS-Policies-For-Recording-And-Playback.html) the default settings of rosbag2, e.g. laser-scan topic 
    * if you use the multi_(real)_robot launch file, set the 'qos_override_file' like in [this example](https://github.com/ovgu-FINken/driving_swarm_infrastructure/blob/master/src/robot_spawner_pkg/params/qos_override_sim.yaml)



## Starting the code

* For real world experiments: place the robots at their starting positions, turn them on
    * Note: Sometimes the robots don't boot correctly -- make sure the laser scanner turns quickly and all the required topics are active (use rqt)
* For simulation experiments: make sure Gazebo launches without any error
* Launch your code on the controlling laptop (if you're using rviz, make sure the tf-positions and/or robot description is active)
* If this wasn't already started with the multi_(real)_robot launch file, now launch __rosbag2__ to record the data

## Staging in experiments

* There are two topics involved in staging experiments:
    * The global topic */command* is for managing global commands: "ready", "go", "stop"
* Each robot should publish a *status* topic, which can be "ready", "running" or "done"
* Each experiment should be designed to adhere to this general procedure (which may be extended in the future, i.e. to reset experiments)
* The command node which sends the commands has a parameter "run_timeout" which can be set to end experiments after a set time
    * You can pass `run_timeout:=100.0` to the default multi-robot launchfiles to set the timer
    * The launch file will stop all nodes, after the command node is shutting down

## Evaluating the data

* The data recorded by rosbag2 is stored in a sqlite database
* It can be analyzed using:
    * any tool processing .csv format (e.g. Excel) -- to create a csv file run `python3 data_aggregation.py -h` in the experiment_measurement folder and adhere to the help description for usage
    * jupyter-notebooks (until a better documentation is available, refer to [this](https://github.com/ovgu-FINken/driving_swarm_infrastructure/issues/21)) -- to import the data, use the ``experiment_measurement`` code (see [example](https://github.com/ovgu-FINken/driving_swarm_infrastructure/blob/master/wiki_assets/example_evaluation.ipynb))