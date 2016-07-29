Files that must be moved:  
* From models/fast_empty_world/fast_empty_world.launch to /opt/ros/jade/share/gazebo_ros/launch/  
```    
$cp models/fast_empty_world/fast_empty_world.launch  /opt/ros/jade/share/gazebo_ros/launch/
```    
* From models/fast_empty_world/fast_empty.world to /usr/share/gazebo-5.0/worlds/  
```    
$cp models/fast_empty_world/fast_empty.world /usr/share/gazebo-5.0/worlds/
```    
* All folders from models/include_models to /home/{user}/.gazebo/models
```    
$cp -a models/include_models/. /home/{user}/.gazebo/models
```    
To Run full Simulation:  
* Run bash script roadnet1.sh or roadnet3.sh from the launch folder 
```     
$./roadnet1.sh
```    
 (One can edit these files to change the way the chaser (called the hero) and the runner (called the intruder) get their goal points)
