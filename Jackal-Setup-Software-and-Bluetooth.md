# Ground Up Jackal Setup
- Download and install image from [clearpath repository](https://packages.clearpathrobotics.com/stable/images/latest/noetic-focal/amd64/)
- Create a live usb with the image.
- Install the image, there is a guided installer that will take you through the process. Make sure to select jackal robot when the option arises. 

## Connect to the Internet
- ``` cd /etc/neplan/```
- For the Jackals with the updated hardware, delete the ```50-clearpath.yaml``` file as this creates an ethernet bridge. 
- Create a new configuration, we are calling ours ```01-netcfg.yaml``` and add in the following information. Indentation is critical. This snippet is setting our ethernet port to a static IP. The IP can be replaced with whatever IP is desired that is not already occupied.
```
network:
  version: 2
  ethernets:
    enp0s1:
      dhcp4: no
      addresses: [192.168.1.27/24]
 ```
(Note: You may need to change the device name "enp0s1" or "enp1s0", check using ```ifconfig``` command)
- Run ``` sudo netplan apply ```, if there are errors, check the configuration file.
- Run ``` ping google.com ``` to verify the connection. 
- Map the MAC address of the robot to the static IP just assigned in the router. This will prevent unnecessary collisions. 

## Make a COHRINT user
- Run the command ```sudo adduser cohrint```
- Run the command ```usermod -aG sudo cohrint```, this is adding the user we just created to the sudoers group
- Log out and log back in as user cohrint

## Install a Broswer for configuring RocketM 2 GHz Basestation
- Run ```sudo apt-get install firefox xorg```, this will install the firefox browser and a minimal GUI
- Reboot and you should be created with a minimal gnome desktop environment.

## Building Catkin Workspace

- [create catkin workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) in home folder
- ```source /opt/ros/noetic/setup.bash```
- ```mkdir -p ~catkin_ws/src```
- ```cd ~/catkin_ws```
- ```catkin_make```
- ```echo 'source ~/catkin_ws/devel/setup.bash' >> ~/.bashrc && source ~/.bashrc```, this adds the sourcing command to our .bashrc, such that it is run in every shell session. 

## Cloning COHRINT Jackal git repository
### Set up ssh key
 - [Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
 - [Adding a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
### Clone the repository
- Clone the cohrint_jackal repo into the src folder of your catkin workspace.
- ```git clone git@github.com:COHRINT/cohrint_jackal.git```
- Enter the following commands:
```
cd cohrint_jackal
git submodule update
git submodule init
```
- Move udev files & reload rules with the following commands
``` 
sudo cp udev/* /lib/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
```
- Move ```startup.sh``` file into home directory, file should end up at ```/home/cohrint/startup.sh```
- In ```startup.sh```, change ROBOT_NAME to proper robot name: tars, kipp, case, etc.
(Note: may have to change /opt/ to /etc/)


## Setting Up Telelop Control
Tell the jackal teleop pkg we're using a ps4 controller.
```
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
replacing X's with the address the ds4drv-pair command gave you. Then repeat the ds4drv-pair command.

To test the jackal connection, start the base

## Install ROS2
- This is necessary for the localinos
### Make sure Ubuntu universe repository is installed and enabled:
Run: 
```apt-cache policy | grep universe```
- Check for the following output:
```
500 http://us.archive.ubuntu.com/ubuntu focal/universe amd64 Packages
    release v=20.04,o=Ubuntu,a=focal,n=focal,l=Ubuntu,c= 
    universe,b=amd64
```
- If you don’t see the above output, run:
```sudo apt install software-properties-common```
```sudo add-apt-repository universe```
### Add ROS 2 repository
- ```sudo apt update && sudo apt install curl gnupg lsb-release```
- ```sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key  -o /usr/share/keyrings/ros-archive-keyring.gpg```
- ```echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null```
- ```sudo sed -i -e 's/ubuntu .* main/ubuntu focal main/g' /etc/apt/sources.list.d/ros2.list```
- Navigate to ```~/etc/```
- Create a new directory “ros2_galactic”: ```sudo mkdir ros2_galactic```
- Navigate into the new directory: ```cd ros2_galactic/```
- Download ros 2 galactic: ```sudo wget https://github.com/ros2/ros2/releases/download/release-galactic-20210716/ros2-galactic-20210616-linux-focal-amd64.tar.bz2```
- Unpack the downloaded ros 2 distribution: ```sudo tar -xvf ros2-galactic-20210616-linux-focal-amd64.tar.bz2```
- Remove the .tar file: ```sudo rm ros2-galactic-20210616-linux-focal-amd64.tar.bz2```
### Install and initialize rosdep
```
sudo apt update
sudo apt install -y python3-rosdep
sudo rosdep init
```
(NOTE: if you get the warning “ERROR: default sources list file already exists” that is OK; continue normally)
```rosdep update```
- Install the missing dependencies: ```rosdep install --from-paths /etc/ros2_galactic/ros2-linux/share --ignore-src -y --skip-keys "cyclonedds fastcdr fastrtps rti-connext-dds-5.3.1 urdfdom_headers"```
- Install the python3 libraries: ```sudo apt install -y libpython3-dev python3-pip```
### Install RTI Connext
- ```sudo apt install -q -y rti-connext-dds-5.3.1```
(NOTE: you will have to agree to a license to install RTI Connext)
- ```cd /opt/rti.com/rti_connext_dds-5.3.1/resource/scripts && source ./rtisetenv_x64Linux3gcc5.4.0.bash; cd -```

## Starting ROS/Jackals
- The Jackal’s launch file is located at ~/startup.sh
- It can be run by doing ```./startup.sh [environment]```
- There are three options for environment:
  - **Indoor** → used for when the jackal is being run indoors but not in the ASPEN lab. Commonly used for development of Jackals
  - **Outdoor** → used for when the Jackal is being run outdoors
  - **Aspen** → used for when the jackal is being run in the ASPEN lab
- What the startup file does:
  - Sources ROS 1 and ROS 1 workspace
  - Exports robot name
  - Runs the corresponding .launch file according to the environment variable above:
    - **Indoor:** launches clearpath jackal file, localinos, bno055 imus. Also initializes rosbag
    - **Outdoor:** launches clearpath jackal file, localinos, bno055 imus, and gps. Also initializes rosbag.
    - **Aspen:** launches clearpath jackal file, localinos, bno055, vicon system connection, and kalman filter. Also initializes rosbag


## Functionality Documentation
On the default jackal, the kernel module hid_generic links the controller as an input. On our custom jackals, the module hid_sony does this. Make sure this module has been loaded, and if not load it. Note make sure the JACKAL_PS4 env variable is set to 1, to ensure the ps4 config file is loaded and not the ps3. 