In COHRINT/self_confidence repo  
* Create a new road network in Road_Network_POMDPX/pre_defined_road_nets.py by adding a new function that uses NetworkX and then choose node types
* Then run roadnet_OG_gen.py also in the Road_Network_POMDPX folder with the arguments: {Name of new road network} {resolution (100 is a good one)}  
    This generates the .pbm map image for the map server, the .png for the gazebo layout, and the .json used to place and determine the type of node  
  
In COHRINT/gazebo_world_builder 
* The pbm and the png(may need to be rotated) must be moved to the maps folder  
* The json file to models/node_info  
* Then 3 new files must be created:  
        a new .yaml for the map server (in launch folder)  
        a new launch file (in launch folder)  
        a new bash script (For convenience, also in launch folder)  
* The bash script will need to send the appropriate arguments into the python scripts it calls 

 