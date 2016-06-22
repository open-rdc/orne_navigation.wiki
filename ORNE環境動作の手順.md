# シミュレータ動作手順

Gazeboの起動
```
$ roslaunch orne_bringup orne_alpha_sim.launch
```

* beta(icart-middle)
```
$ roslaunch orne_bringup orne_beta_sim.launch
```

以降ナビゲーション周辺については以下実機の2.以降を参照してください．

# 実機動作手順

* paramをコピーする(一回実行すればOK)
 ```
 $ ./orne_setup/scripts/create_robot_params
 ```

1. ドライブの起動
 * alpha
  ```
  $ roslaunch orne_bringup orne_alpha.launch
  ```
 * beta
  ```
  $ roslaunch orne_bringup orne_beta.launch
  ```
2. 用途に合わせて
 * 地図の作成
   * 地図を作る
    ```
    $ roslaunch orne_navigation_executor build_map_teleop.launch
    ```
    * 地図を保存する
     ```
     $ rosrun map_server map_saver -f 地図の名前
     ```

 * 作った地図にwaypointsを置く
   * ジョイスティック
     ```
     $ roslaunch orne_navigation_executor record_waypoints_joy.launch map_file:=フルパスでmapのyamlファイルを指定
     ```
    * rviz
     ```
     $ roslaunch orne_navigation_executor record_waypoints_viz.launch map_file:=フルパスでmapのyamlファイルを指定
     ```

 * 自律走行
   * ナビゲーション
     * alpha
       ```
       $ roslaunch orne_navigation_executor play_waypoints_nav.launch map_file:=フルパスでmapのyamlファイルを指定
       ```

     * beta
       ```
       $ roslaunch orne_navigation_executor play_waypoints_nav_beta.launch map_file:=フルパスでmapのyamlファイルを指定
       ```

  * 開始コマンド
     ```
     $ rostopic pub -1 /syscommand std_msgs/String "start"
     ```