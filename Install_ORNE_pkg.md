# How to install ORNE package

We explain installing ORNE pakage
to Ubuntu 16.04 that set up ROS.

## 1.Install pytyon-catkin-tools
```sh
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
$ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
$ sudo apt-get update
$ sudo apt-get install python-catkin-tools
```
## 2.Set up workspace
```
$ mkdir -p catkin_ws/src
$ cd catkin_ws/src
$ catkin_init_workspace
$ cd ../
$ catkin build
```
## 3.Install YPSpur
```
$ cd ~/catkin_ws/src
$ git clone https://github.com/DaikiMaekawa/ypspur.git
```

## 4.Install orne_navigation
```
$ git clone https://github.com/open-rdc/orne_navigation
$ wstool init
$ wstool merge orne_navigation/orne_pkgs.install
$ wstool up
```

After that, execute these command to solve makedependency.
```
$ cd ~/catkin_ws/src
$ rosdep install --from-paths . --ignore-src --rosdistro $ROS_DISTRO -y
```

Setting up is over. Let's build
```
$ catkin build
```

### When it comes out with "not find ypspur.h"
Change CMakeList.txt line 24 in icart_mini_driver to execute these and
rebuild
```
fing_pacage(YPSpur)-> fing_pacage(ypspur)
or
fing_pacage(ypspur)->fing_pacage(YPSpur)
```

At last
```
$ echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
```
