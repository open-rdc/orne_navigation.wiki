# How to operate ORNE

Setitng : Copy udev rules and robot param (**First time only**).
```
$ rosrun orne_setup create_robot_params
$ rosrun orne_setup create_udev_rules
```

## 1. Bringing up
### Bringing up in a simulation
* orne_alpha
```
$ roslaunch orne_bringup orne_alpha_sim.launch
```

* orne_beta (icart-middle)
    * Using a only forward URG
    ```
    $ roslaunch orne_bringup orne_beta_sim.launch
    ```
    * Using forward and retral URGs
    ```
    $ roslaunch orne_bringup orne_beta_2urg_sim.launch
    $ roslaunch orne_bringup laserscan_multi_merger.launch
    ```


### Bringing up in a real robot
* orne_alpha
```
$ roslaunch orne_bringup orne_alpha.launch
```

* orne_beta (icart-middle)
    * Using a only forward URG
    ```
    $ roslaunch orne_bringup orne_beta.launch
    ```
    * Using forward and retral URGs
    ```
    $ roslaunch orne_bringup orne_beta_2urg.launch
    $ roslaunch orne_bringup laserscan_multi_merger.launch
    ```

# Execute the following, depending on usage

## Operating via joy stick
```
$ roslaunch icart_mini_driver teleop_joy.launch
```

## Building a map
1. Creating a map
```
$ roslaunch orne_navigation_executor build_map_teleop.launch
```  
If you want to save map, run map_saver node like folloing command.
```
$roslaunch map_saver map_server -f MAP_FILE_NAME
```

2. Creating cost map  
In directory where MAP_FILE exists.
```
$ cp MAP_FILE.yaml MAP_FILE_forcostmap.yaml
```

## Record waypoints
  * rviz
  ```
  $ roslaunch orne_navigation_executor record_waypoints_viz.launch
  ```
  * joy stick
  During running, waypoints are recorded by pressing 1(□) button of the joy stick. When you put 2D_Nav_Goal at the goal point in rviz,
  waypoints will be saved.
  ```
  $ roslaunch orne_navigation_executor record_waypoints_joy_{alpha/beta}.launch map_file:=MAP_FILE_NAME
  ```
  Note:
    * Filenames must be specified in the full path.
    * Waypoints are saved in ~/catkin_ws/src/orne_navigation_executor/waypoint_cfg
    * MAP_FILE_NAME does not contain ".bag"

## Navigation
If you want to start automated navigation via waypoints, click "StartWaypointsNavigation" button on Rviz
* Waypoints navigation
```
$ roslaunch orne_navigation_executor play_waypoints_nav_{alpha/beta}.launch
```

* waypoints navigation with an optional map file
```
$ roslaunch orne_navigation_executor play_waypoints_nav_{alpha/beta}.launch map_file:=MAP_FILE_NAME
```

* waypoints navigation with an optional waypoints file
```
$ roslaunch orne_navigation_executor play_waypoints_nav_{alpha/beta}.launch waypoints_file:=WAYPOINT_NAME
```
Note :
* MAP_FILE_NAME and WAYPOINT_NAME must be specified in the full path.
* MAP_FILE_NAME does not contain ".bag"
