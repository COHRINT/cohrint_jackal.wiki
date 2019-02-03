# Ground Up Jackal Setup
- Load Ubuntu 14 onto a new jackal
- Connect via ethernet & update apt & upgrade pkgs (apt-get update && apt-get upgrade)
- [Install ros-indigo](http://wiki.ros.org/indigo/Installation/Ubuntu) (ros-indigo-ros-base)
- Install git, gcc, g++
- [create catkin workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) in home folder
- ``` echo 'source ~/catkin_ws/devel/setup.bash' >> ~/.bashrc && source ~/.bashrc ```
- Follow Installing Jackal Pkgs section
- Setup the Rocket M2 by following the steps on the Rocket M2 Setup page
- Go to the Home page and follow the steps of setting up the cohrint_jackal repo
- Set up ssh with the following commands
```
sudo apt-get install openssh-server
sudo ufw allow 22
```
- Ssh into the jackal and follow the Setting Up Telelop Control section below
# Installing Jackal Pkgs
We cannot install the jackal ros indigo packages without adding the jackal ppa first. Add the following ppa:
```
wget https://packages.clearpathrobotics.com/public.key -O - | sudo apt-key add -
sudo sh -c 'echo "deb https://packages.clearpathrobotics.com/stable/ubuntu $(lsb_release -cs) main" > /etc/apt/sources.list.d/clearpath-latest.list'
sudo apt-get update
```
Install the following packages
```
sudo apt-get install ros-indigo-jackal-desktop ros-indigo-jackal-robot
```
# Setting Up Telelop Control
Tell the jackal teleop pkg we're using a ps4 controller.
```
sudo apt-get install python-ds4drv
echo 'export JACKAL_PS4=1' >> ~/.bashrc
source ~/.bashrc
```
Put the ps4 controller in pair mode by holding the Playstation and Share button. Pair the jackal with the controller
```
sudo ds4drv-pair
```
NOTE: If you get the error '**Device is not available. No such device.**' Certain kernels do not work with pairing the controller. One kernel that we know works is 4.14.16. Try upgrading your kernel.  
NOTE: If you get the error **Creating device failed: org.bluez.Error.AlreadyExists: Already Exists**, clear the mac address with
```
sudo bluez-test-device remove XX:XX:XX:XX:XX:XX
```
replacing xx's with the address the ds4drv-pair command gave you. Then repeat the ds4drv-pair command.

To test the jackal connection, start the base
## Starting the Teleop
Start the jackal base
```
roslaunch jackal_base base.launch
```
NOTE: The default udev rule provided by Clearpath is incorrect. We provide a correct udev rule for the sony controllers.


## Functionality Documentation
On the default jackal, the kernel module hid_generic links the controller as an input. On our custom jackals, the module hid_sony does this. Make sure this module has been loaded, and if not load it. Note make sure the JACKAL_PS4 env variable is set to 1, to ensure the ps4 config file is loaded and not the ps3. 