## Install
[本家](https://github.com/SMRT-AIST/interactive_slam#installation)に書いてある  
ORNEのwsとディレクトリを分けても問題ない．(catkin_lego_wsを新規作成するなど)

## Run
SLAMの実行  
*Interactive SLAMを使う場合は`odometry_saver`が必要  
`
$ roslaunch lego_loam run.launch
`

bagファイルの再生  
`
$ rosbag play --clock PATH_TO_bag
`

## 補足
### Param
[LeGO-LOAMのparamの場所](https://github.com/RobustFieldAutonomyLab/LeGO-LOAM/blob/master/LeGO-LOAM/include/utility.h)

111行目，`extern const float sensorMinimumRange = 1.0;`はロボットと一緒に歩く人が映らないように調節すると良い

### Save map
catkin_ws/src/mapOptmization.cpp 730行目辺りsavePCDFileASCII関数を使う  
第一引数がマップをセーブするための引数

### Interactive SLAM
[Interactive SLAM](https://github.com/open-rdc/orne_navigation/wiki/Interactive-SLAMの使い方)を併せて使うと良い