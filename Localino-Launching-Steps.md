# Steps to launch the localinos
1. Start a roscore and on a base station laptop and run 
```
$ roslaunch localino traffic.launch
```
2. On each new computer set rosmaster as the base station, set the ROBOT_NAME environment variable and run 
```
$ roslaunch localino localino.launch
```