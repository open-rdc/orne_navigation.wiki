環境構築
---
```
$ sudo apt-get install python-catkin-tools
$ mkdir -p catkin_ws/src
$ cd catkin_ws/src
$ git clone https://github.com/DaikiMaekawa/ypspur.git
$ catkin build
$ git clone https://github.com/open-rdc/icart
$ wstool init
$ wstool merge icart/icart_mini.install
$ wstool up
$ rm -r icart_mini
$ git clone https://github.com/DaikiMaekawa/fulanghua_navigation.git
$ git clone https://github.com/open-rdc/orne_navigation.git
$ cd icart
$ rosdep install --from-paths . --ignore-src --rosdistro $ROS_DISTRO -y
$ cd ..
$ cd fulanghua_navigation
$ rosdep install --from-paths . --ignore-src --rosdistro $ROS_DISTRO -y
$ cd ..
$ catkin build
```