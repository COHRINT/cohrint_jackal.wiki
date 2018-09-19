1. After you have done the General Setup (on Home page), start a roscore and on a base station laptop and then start the traffic director by running 
```
$ roslaunch localino traffic.launch
```
2. On each computer set the rosmaster as the base station, set the ROBOT_NAME environment variable and with the localino connected run 
```
$ roslaunch localino localino.launch
```