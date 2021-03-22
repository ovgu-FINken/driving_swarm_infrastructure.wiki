## Preparation

* Have Launchfiles and code ready
* Record a map if you plan to do real experiments
* Convert the map to a gazebo world (in case you want to do both real+simulated env)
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