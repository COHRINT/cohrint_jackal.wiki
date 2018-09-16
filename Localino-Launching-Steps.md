1. After you have done the General Setup, start a roscore and on a base station laptop and run 
```
$ roslaunch localino traffic.launch
```
2. On each computer set the rosmaster as the base station, set the ROBOT_NAME environment variable and with the localino connected run 
```
$ roslaunch localino localino.launch
```