環境構築
---
Ubuntu14.04上にROSのセットアップがすでになされている環境を対象にORNEの環境構築について解説します

python-catkin-toolsの用意
```sh
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
$ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
$ sudo apt-get update
$ sudo apt-get install python-catkin-tools
```
Workspaceの用意
```
$ mkdir -p catkin_ws/src
$ cd catkin_ws/src
$ catkin_init_workspace
$ catkin_build
```
YPSpurの用意
```
$ cd ~/catkin_ws/src
$ git clone https://github.com/DaikiMaekawa/ypspur.git
$ catkin build
```

orne_navigationの用意
```
$ git clone https://github.com/open-rdc/orne_navigation
$ wstool init
$ wstool merge orne_navigation/orne_pkgs.install
$ wstool up
```
ここでできたicart_mini, fulanghua_navigation, orne_navigationの3つのディレクトリで以下のコマンドを実行して依存関係を解決してください．
```
$ rosdep install --from-paths . --ignore-src --rosdistro $ROS_DISTRO -y
```

準備完了です．ビルドしましょう．
```
$ catkin build
```

最後に
```
$ echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
```