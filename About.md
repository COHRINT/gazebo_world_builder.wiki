This simulation runs in gazebo-5.0 using ROS-JADE, with husky robots and the ROS navigation package.  The gazebo world ends up as a road network where nodes are the intersections between the different roads.  Each node can be either a sensor, an exit or just empty.   

Some features are...  
* Gives the runner a randomly generated goal node every time its previous goal node is reached
* Sends the chaser a new goal point whenever a sensor is tripped 
* When the runner and the chaser get with in 4 meters of each other the simulation starts shutting down and stops both of the robots
* When the runner collides with the exit node the simulation will also start to shut down and stop both robots
* The simulation is run faster than real time, how much faster depends on a number of different factors including the number of models in the simulation and their complexity.
* The placement and type of the node is determined using the .json file located in models/node_info.  The .json file is generated in the COHRINT/self_confidence repo


