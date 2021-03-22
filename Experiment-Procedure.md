## Preparing Experiments

* __Prerequisite__: code and respective launch files are ready, i.e.:
    * the launch file for your own navigation code
    * multi_robot.launch.py for simulated environment, multi_real_robot_fixed_pos.launch.py for real environment (both starting the map server, localisation with amcl and initial pose publisher, rviz, [rosbag recording](##gathering-data))
    * ! Make sure you are familiar with all the required parameters/files you need to pass to the launch files

* Define the __scenarios__ (real and/or simulated world, environment, swarm properties, task)

* For real world experiments: record a __map__ (--> [how to](https://github.com/ovgu-FINken/driving_swarm_infrastructure/wiki/Record-a-map-with-a-real-Turtlebot3))
* For simulation world experiments: convert this map to a __gazebo__ world (with [map2gazebo](https://github.com/ovgu-FINken/driving_swarm_infrastructure/blob/master/src/map2gazebo/launch/mapfromfile2gazebo.launch.py))

* Equip all charging stations with uncharged batteries, equip all robots with fully charged batteries


## Gathering data

* In order to gather data you will need the tool rosbag2
* This tool needs a configuration, stating which topics will be recorded 
* Pay attention to the qos-profile the topic has -- especially for the laser-scan topic


## Starting the code

* start the robots
* launch your code on the controlling Laptop
* launch rosbag2, to record the data

## Staging in experiments

* There are two topics involved in staging experiments:
* The global topic */command* is for managing global commands: "ready", "go", "stop"
* Each robot should publish a *status* topic, which can be "ready", "running" or "done"
* Each experiment should be designed to adhere to this general procedure (which may be extended in the future, i.e. to reset experiments)

## Evaluating the data

* The data recorded by rosbag can be analyzed using jupyter-notebooks
* To import the data, use the ``experiment_measurement`` code, see an example at TBD