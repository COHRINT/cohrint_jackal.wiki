# Cohrint Jackal Wiki
* Please see Jackal Setup General and Bluetooth for a tutorial on creating a new jackal.
* See Repo Setup for instructions on setting up this repo
* [Physical Layout](https://github.com/COHRINT/cohrint_jackal/wiki/Physical-Layout)

## Running a Jackal
Upon powering up a jackal, it will assume teleop control via a bluetooth controller.
Upon sshing into a jackal <u>your sshing device be set as the rosmaster</u>.
To stop the running bluebooth teleop control, type the command:
```
kros
```
This will kill all running ros processes and start you off with a clean slate. You will need to enter your password b/c the roscore on startup runs as a root process and needs root permissions to kill.   
By default your sshing device is the set as the rosmaster, but if that ever changes you can reset your laptop as the rosmaster with: 
```
lapm
```
for **lap**top ros**m**aster.
Should you need to set the jackal as the rosmaster type
```
jackm
```
for **jack**al ros**m**aster.

## Repo Setup (for all packages)
With ROS Installed (See Jackal Ground Up Setup for creating a new jackal)
1. Clone the repo into the src folder of your catkin workshpace.
2. Enter the following commands
```
cd cohrint_jackal
git submodule update
git submodule init
```
2. Move udev files & reload rules with the following commands
```
cd cohrint_jackal
sudo cp udev/* /lib/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
```
3. Create a virtualenv and install the following packages
```
sudo apt-get install python3-pip
sudo pip3 install pyyaml rospkg pyserial
```
3. build the catkin workspace and source it


## Dependencies
pyserial

## GPS
[As root] usermod -a -G dialout MY_USER_NAME
Notes:

* Green LED indicates antenna is recieving data
* SUDO terminal permissions wipe upon logout [need for serial]
* dmesg |grep tty to identify USB port
* sudo chmod a+rw /dev/ttyACM0

## Localinos
* [Launching Steps](https://github.com/COHRINT/cohrint_jackal/wiki/Localino-Launching-Steps)
* [Code Documentation](https://github.com/COHRINT/cohrint_jackal/wiki/Localino-Code-Documentation)
* [Ground Up Development](https://github.com/COHRINT/cohrint_jackal/wiki/Localino-Ground-Up-Development)
## Gladiator IMU
Follow the general set up and launch the gladiator node
```
$ roslaunch gladiator gladiator.launch
```
## Rocket M2
* [Full Tutorial](https://github.com/COHRINT/cohrint_jackal/wiki/Rocket-M2-Setup)