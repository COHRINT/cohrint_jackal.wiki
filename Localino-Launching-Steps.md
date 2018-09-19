1. After you have done the General Setup (on Home page), on a base station laptop, do the following: start a roscore and start the traffic director with 
```
$ roslaunch localino traffic.launch
```
2. On each computer set the rosmaster as the base station, set the ROBOT_NAME environment variable and with the localino connected run 
```
$ roslaunch localino localino.launch
```