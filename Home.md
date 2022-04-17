## Setup Ubuntu For Fast Planner
1) Set up Jetpack 46

2) Update & Upgrade
```shell
$ sudo apt-get update
$ sudo apt-get upgrade
```
3) Install Nano
``` 
$ sudo apt-get install nano
```
4) Install pip for Python 
```
$ sudo apt install python3-pip
$ pip3 --version
Output: pip 9.0.1 from /usr/lib/python3/dist-packages (python 3.6)

$ sudo apt install python-pip
$ pip --version
Output: pip 9.0.1 from /usr/lib/python2.7/dist-packages (python 2.7)
```
5) Install Jetson stats
``` 
$ sudo -H pip install -U jetson-stats

# active
$ sudo systemctl restart jetson_stats.service
```
Logout or reboot this board, then enable swapfile 8GB

6) Install Catkin tools
```shell
$ sudo apt-get install ros-melodic-catkin python-catkin-tools 
```
7) Install ROS-Melodic

```shell
## Install ROS ##

# setup source.list # 
# below is a command, note to copy #
$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list' 

# setup keys #
$ sudo apt install curl 

$ curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -

# installation #
$ sudo apt update 

$ sudo apt install ros-melodic-desktop-full

# environment setup #
$ echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc 

$ source ~/.bashrc

# dependencies #
$ sudo apt install python-rosinstall python-rosinstall-generator python-wstool build-essential

# rosdep #
$ sudo apt install python-rosdep 

$ sudo rosdep init 

$ rosdep update 
```
8) Install Mavros

```shell
$ sudo apt install ros-melodic-mavros ros-melodic-mavros-msgs ros-melodic-mavros-extras 

$ wget https://raw.githubusercontent.com/mavlink/mavros/master/mavros/scripts/install_geographiclib_datasets.sh 

$ chmod +x install_geographiclib_datasets.sh 

$ sudo ./install_geographiclib_datasets.sh 
```
```shell
$ sudo apt-get install python-jinja2

$ sudo apt install python-pip

$ sudo pip install numpy toml
```


#### if it happens error 
![Screenshot from 2022-01-18 16-12-40](https://user-images.githubusercontent.com/69444682/149906485-2c94cb40-21ef-4748-a66f-7a12e77b9f46.png)
Please rerun this package as below (can rerun twice) :
```
$ catkin build mutil_map_server
```

#### if it happens error             
![Screenshot from 2022-01-18 15-49-57](https://user-images.githubusercontent.com/69444682/149904375-795eedb7-16ea-4b13-b733-8ba1aec35f97.png)
Please correct it as below:
```
$ sudo nano /opt/ros/melodic/share/cv_bridge/cmake/cv_bridgeConfig.cmake
change link directory to opencv folder :
from "/usr/include/opencv" to "/usr/include/opencv4"
```
![Screenshot from 2022-01-18 16-09-11](https://user-images.githubusercontent.com/69444682/149905917-53eaa17c-bfca-4d3d-b44f-52834eef0e96.png)

[Err] [REST.cc:205] Error in REST request
-----------------------------------------

Preflight Fail: High Accelerometer Bias
[ERROR] [1648489720.906407535, 3544.900000000]: FCU: Preflight Fail: High Accelerometer Bias
-------------------------------------------------------------------------------------------------------------------------------------------------
![Screenshot from 2022-03-29 01-26-41](https://user-images.githubusercontent.com/69444682/160462764-7e5360e3-38ae-4aa6-8377-9dd8f57cd5b6.png)

Error about Rosbag Record. Furthermore, Reduce bag file's capacity
--------------------------
```shell
$ rosbag record -o ~/ -a -x "(.*)theora(.*)|(.*)compressed(.*)|(.*)global_position(.*)|(.*)imu(.*)"
```

----------------------------------------------
## Hi, everyone. Welcome to tdbot !

<details>
<summary><b>Getting Started with tdbot :point_left:</b></summary>
<!-- MarkdownTOC -->

1. [Ubuntu](#ubuntu)
    1. [Make all the Python scripts executable](https://github.com/Dieptranivsr/DroneIVSR/wiki/Make-all-the-Python-scripts-executable)
    1. [Alternative default is python 3](https://github.com/Dieptranivsr/DroneIVSR/wiki/Alternative-default-is-python-3)

1. [Github](#github)
    1. [Command Line Github](https://github.com/Dieptranivsr/DroneIVSR/wiki/Communication-with-Github)

1. [C++](#c++)
    1. [Getting the index of the min of elements in the array](https://github.com/Dieptranivsr/DroneIVSR/wiki/Getting-the-index-of-the-min-of-elements-in-the-array)
    1. [Assigns the given value to the elements in the range (vector)](https://github.com/Dieptranivsr/DroneIVSR/wiki/Assigns-the-given-value-to-the-elements-in-the-range-(vector))
    1. [Templates](#templates)
        1. [How do templates work](https://github.com/Dieptranivsr/DroneIVSR/wiki/Templates)
        1. [Templates and Static variables](https://github.com/Dieptranivsr/DroneIVSR/wiki/Templates-and-Static-variables)
        1. [Templates and Default Arguments](https://github.com/Dieptranivsr/DroneIVSR/wiki/Templates-and-Default-Arguments)
        1. [Implementing Stack Using Class Templates](https://github.com/Dieptranivsr/DroneIVSR/wiki/Implementing-Stack-Using-Class-Templates)
        1. [Overloading function templates](https://github.com/Dieptranivsr/DroneIVSR/wiki/Overloading-function-templates)
    1. [Hashing](#hashing)
        1. [Introduction](https://github.com/Dieptranivsr/DroneIVSR/wiki/Introduction-(Hashing))
        1. [Index Mapping](https://github.com/Dieptranivsr/DroneIVSR/wiki/Index-Mapping-(or-Trivial-Hashing)-with-negatives-allowed)
        1. [Separate Chaining](https://github.com/Dieptranivsr/DroneIVSR/wiki/Separate-Chaining)
            1. [Hashtable using Singly Linked List](https://github.com/Dieptranivsr/DroneIVSR/wiki/Program-for-hashing-with-chaining)
            1. [Hashtables Chaining with Doubly Linked Lists](https://github.com/Dieptranivsr/DroneIVSR/wiki/Hashtables-Chaining-with-Doubly-Linked-Lists)
        1. [Open Addressing](https://github.com/Dieptranivsr/DroneIVSR/wiki/Open-Addressing)
    1. [Linked List](#linked-list)
        1. [Introduction](https://github.com/Dieptranivsr/DroneIVSR/wiki/Introduction-(Linked-List))
            1. [Binary Search on Singly Linked List](https://github.com/Dieptranivsr/DroneIVSR/wiki/Binary-Search-on-Singly-Linked-List)
            1. [Find the middle of a given linked list](https://github.com/Dieptranivsr/DroneIVSR/wiki/Find-the-middle-of-a-given-linked-list)
        1. [Inserting a node](https://github.com/Dieptranivsr/DroneIVSR/wiki/Inserting-a-node)
            1. [How to write C functions that modify head pointer of a Linked List](https://github.com/Dieptranivsr/DroneIVSR/wiki/How-to-write-C-functions-that-modify-head-pointer-of-a-Linked-List%3F)
        1. [Deleting a node](https://github.com/Dieptranivsr/DroneIVSR/wiki/Deleting-a-node-(-Linked-list))
        1. [Delete a Linked List node at a given position](https://github.com/Dieptranivsr/DroneIVSR/wiki/Delete-a-Linked-List-node-at-a-given-position)
    1. [Doubly Linked List](#doubly-linked-list)
        1. [Introduction and Insertion](https://github.com/Dieptranivsr/DroneIVSR/wiki/Introduction-and-Insertion-(Doubly-Linked-List))
            1. [XOR Linked List](https://github.com/Dieptranivsr/DroneIVSR/wiki/XOR-Linked-List-%E2%80%93-A-Memory-Efficient-Doubly-Linked-List---Part-2#linked-list)
            1. [XOR Linked List - Part 2](https://github.com/Dieptranivsr/DroneIVSR/wiki/XOR-Linked-List-%E2%80%93-A-Memory-Efficient-Doubly-Linked-List---Part-2)
        1. [Delete a node](https://github.com/Dieptranivsr/DroneIVSR/wiki/Delete-a-node-in-a-Doubly-Linked-List)
        1. [Delete a Doubly Linked List node at a given position](https://github.com/Dieptranivsr/DroneIVSR/wiki/Delete-a-Doubly-Linked-List-node-at-a-given-position)
1. [Python](#python)
    1. [Getting the index of the min of elements in the array](https://github.com/Dieptranivsr/DroneIVSR/wiki/Getting-the-index-of-the-min-of-elements-in-the-array--python-)

1. [Android](#android)
    1. [Could not start AVD](https://github.com/Dieptranivsr/DroneIVSR/wiki/Could-not-start-AVD)

<!-- /MarkdownTOC -->
</details>