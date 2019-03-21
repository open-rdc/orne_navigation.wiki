# How to install the ORNE package

We will explain how to install the ORNE package
onto Ubuntu 16.04, which has ROS installed.

## 1. Install python-catkin-tools
```sh
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
$ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
$ sudo apt-get update
$ sudo apt-get install python-catkin-tools
```

## 2. Install velodyne and PCL package
```
$ sudo apt-get install ros-kinetic-velodyne
```
Installing PCL just in case.
```
$ sudo apt-get install ros-kinetic-perception-pcl
```

## 3.Set workspace
```
$ mkdir -p catkin_ws/src
$ cd catkin_ws/src
$ catkin_init_workspace
$ cd ../
$ catkin build
```
## 4.Install YPSpur
```
$ cd ~/catkin_ws/src
$ git clone https://github.com/DaikiMaekawa/ypspur.git
```

## 5.Install orne_navigation
Make sure you are in the below directory.
```
$ cd {PATH_TO_CATKIN}/{CATKIN_WORKSPACE}/src
```
```
$ git clone https://github.com/open-rdc/orne_navigation
$ wstool init
$ wstool merge orne_navigation/orne_pkgs.install
$ wstool up
```

After that, execute these command to solve make-dependency.
```
$ cd ~/catkin_ws/src
$ rosdep install --from-paths . --ignore-src --rosdistro $ROS_DISTRO -y
```

Setting up is finished. Let's build
```
$ catkin build
```

### When it exports "not find ypspur.h"
Change CMakeList.txt line 24 in icart_mini_driver to execute these and
rebuild
```
fing_pacage(YPSpur)-> fing_pacage(ypspur)
or
fing_pacage(ypspur)->fing_pacage(YPSpur)
```

Finally,
```
$ echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
```
