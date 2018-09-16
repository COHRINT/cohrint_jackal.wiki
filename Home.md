# Cohrint Jackal Wiki
## General Setup (for all packages)
1. Move all contents of the udev directory to /lib/udev/rules.d
2. Reload udev rules
3. build the catkin workspace and source it


## Dependencies
pyserial

## GPS
[As root] usermod -a -G dialout MY_USER_NAME
Notes:

* Green LED indicates antenna is recieving data
* SUDO terminal permissions wipe upon logout [need for serial]
* dmesg |grep tty to identify USB port

## Localinos
* [Launching Steps](https://github.com/COHRINT/cohrint_jackal/wiki/Localino-Launching-Steps)
* [Code Documentation](https://github.com/COHRINT/cohrint_jackal/wiki/Localino-Code-Documentation)
* [Ground Up Development](https://github.com/COHRINT/cohrint_jackal/wiki/Localino-Ground-Up-Development)
## Gladiator IMU
TODO: calibration

TODO
## Rocket M2
* [Full Tutorial](https://github.com/COHRINT/cohrint_jackal/wiki/Rocket-M2-Setup)