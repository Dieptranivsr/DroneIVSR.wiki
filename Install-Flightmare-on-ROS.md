1. Install ROS melodic on Ubuntu 18.04
2. Install dependence libraries
```shell
$ sudo apt-get update
$ sudo apt-get install -y --no-install-Recommend \
   build-essential \
   cmake \
   libzmqpp-dev \
   libopencv-dev 
```
3. Install Gazebo 9.0
4. Install dependence ROS packages
```shell
$ sudo apt-get install libgoogle-glog-dev protobuf-compiler ros-$ROS_DISTRO-octomap-msgs ros-$ROS_DISTRO-octomap-ros ros-$ROS_DISTRO-joy python-vcstool
```
5. Install compile tools
```shell
$ sudo apt-get install python-pip 
$ sudo pip install catkin-tools
```
6. Make sure that protobuf compiler version is 3.0.0
```shell
$ protoc--version
```
OR build Protobuf from Source
6.1) Clone the protobuf repository and checkout the correct version
```shell
cd /<source_root>/
git clone https://github.com/protocolbuffers/protobuf.git
cd protobuf
git checkout v3.0.0
```
6.2) Apply below patch to file `/<source_root>/protobuf/autogen.sh`

