Installation Guide
> * Requirements
> * Installation
> * Fix bug
> * Change source code
> * Simulation

<details>
<summary><b>Table of Contents :point_left:</b></summary>
<!-- MarkdownTOC -->

1. [x] [Requirements](#install-gstreamer)
1. [x] [Installation](#installation)
1. [x] [Fix bug](#using-gstreamer)
1. [x] [Change source code](#live-streaming)
1. [x] [Simulation](#generate-a-gstreamer-pipeline-diagram)
</details>


## Install Gstreamer
================= 
- Ubuntu 18.04
- ROS melodic

## Installation
================= 
- Clone this package into your ~/catkin_ws/src
```
$ cd ~/catkin_ws/src
$ git clone https://github.com/mzahana/px4_fast_planner.git
```

- setup all dependencies as follows
```
$ cd ~/catkin_ws/src/px4_fast_planner/install
$ ./setup.sh
```

## Change source code (version Dieptranivsr)
================= 
- Step1. Instead of FastPlanner folder as your folder respectively
- Step2. Instead of px4_fast_planner folder as your folder respectively (can be ignored model folder)

## Running in Simulation
================= 
```
$ roslaunch px4_fast_planner px4_fast_planner.launch
$ rostopic pub --once /move_base_simple/goal geometry_msgs/PoseStamped "header:
  seq: 0
  stamp:
    secs: 0
    nsecs: 0
  frame_id: ''
pose:
  position:
    x: 19.0
    y: 15.0
    z: 3.0
  orientation:
    x: 0.0
    y: 0.0
    z: 0.0
    w: 1.0"
```