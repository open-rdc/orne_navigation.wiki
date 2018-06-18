# How to move of ORNE


Setitng : Copy udev rules and robot param(First time only)
```
$ rosrun orne_setup create_robot_params
$ rosrun orne_setup create_udev_rules
```

1. Bring up real / simulated robot
  * Buring up the simulated robot
    ```
    $ roslaunch orne_bringup orne_{alpha | beta}_sim.launch
    ```

  * Buring up the real robot
    ```
    $ roslaunch orne_bringup orne_{alpha | beta}.launch
    ```

2. Execute the following depending on usage
  * Operating by using joy stick
  ```
  $ roslaunch icart_mini_driver teleop_joy.launch
  ```

  * Build map
    ```
    $ roslaunch orne_navigation_executor build_map_teleop.launch
    ```  
    If you want to save map, run map_saver node like folloing command
    ```
    $roslaunch map_saver map_server -f file_name
    ```

  * Recode waypoints
    * rviz
    ```
    $ roslaunch orne_navigation_executor record_waypoints_viz.launch
    ```
    * joy stick
    During running, waypoints are recorded by pressing 1(□) button of the joy stick. When you put 2D_Nav_Goal at the goal point in rviz,
    waypoints are saved.
    ```
    $ roslaunch orne_navigation_executor record_waypoints_joy_{alpha | beta}.launch map_file:=file_name
    ```
    Note
      * that filename must be specified in the full path.
      * waypoints are saved in ~/catkin_ws/src/orne_navigation_executor/waypoint_cfg

  * Navigation
    If you want start waypoints navigation, cleck "StartWaypointsNavigation" button on Rviz
    * Waypoints navigation
    ```
    $ roslaunch orne_navigation_executor play_waypoints_nav_{alpha | beta}.launch
    ```

    * waypoints navigation with an optional map file
    ```
    $ roslaunch orne_navigation_executor play_waypoints_nav_{alpha | beta}.launch map_file:=file_name
    ```

    * waypoints navigation with an optional waypoints file
    ```
    $ roslaunch orne_navigation_executor play_waypoints_nav_{alpha | beta}.launch waypoints_file:=waypoints_name
    ```
    Note : map_file and waypoints_file must be specified in the full path.
