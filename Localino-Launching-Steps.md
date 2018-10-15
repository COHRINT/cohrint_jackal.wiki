**Note: Only 1 localino per computer**
1. After you have done the General Setup (on Home page), on a base station laptop, do the following: 
- start a roscore
- start the traffic director with 
```
$ roslaunch localino traffic.launch
```
2. On each computer supporting a localino:
- be on the same local network as the base station
- set the rosmaster as the base station's IP, and set your ROS_IP to be your IP address
```
$ export ROS_MASTER_URI=http://BASE_STATION_IP_ADDRESS:11311
$ export ROS_IP=$(hostname -I)
``` 
- set the ROBOT_NAME environment variable
- connect a localino and start the localino driver node with  
```
$ roslaunch localino localino.launch
```
NOTE if debugging output is desired, set the debug argument to true
```
$ roslaunch localino localino.launch debug:=true
```