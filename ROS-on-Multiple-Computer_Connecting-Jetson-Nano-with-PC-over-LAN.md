# Communicate to Jetson Nano over LAN from Laptop/PC Desktop

1. Know IP address's of your Laptop/PC Desktop
```shell
$ ifconfig
or
$ hostname -I
```
![156893918-9566a357-d5a5-42f9-accc-3af6234ffe39](https://user-images.githubusercontent.com/69444682/157685572-2e3b45e8-df5b-46d6-91fd-fc494cd5086a.png)

So finally:
- Master PC IP: 192.168.68.38
- Slave PC IP/ Jetson Nano: 192.168.68.66

2. Configuring the .bashrc file

We need to say our computer who is the master computer running ROS and what is there's IP in the network. Since Computers running ROS don’t know there IP address.

Firstly, in Master PC, open terminal and type:
```shell
$ gedit .bashrc
```
go to the bottom of your .bashrc file and paste then save it
```shell
export ROS_MASTER_URI=http://localhost:11311/
export ROS_HOSTNAME=192.168.68.38
export ROS_IP=192.168.68.38
```
In the first line, we specify the address of the master along with the port to operate.
```shell
export ROS_MASTER_URI=http://localhost:11311/
```