1. After you have done the General Setup (on Home page), on a base station laptop, do the following: 
- start a roscore
- start the traffic director with 
```
$ roslaunch localino traffic.launch
```
2. On each computer supporting a localino:
- connect to the same local network as the base station
- set the rosmaster as the base station, 
- set the ROBOT_NAME environment variable
- connect a localino and start the localino driver node with  
```
$ roslaunch localino localino.launch
```