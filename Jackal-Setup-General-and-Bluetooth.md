# General Setup
We cannot install the jackal ros indigo packages without adding the jackal ppa first. Add the following ppa:
```
wget https://packages.clearpathrobotics.com/public.key -O - | sudo apt-key add -
sudo sh -c 'echo "deb https://packages.clearpathrobotics.com/stable/ubuntu $(lsb_release -cs) main" > /etc/apt/sources.list.d/clearpath-latest.list'
sudo apt-get update
```
Install the following packages
```
sudo apt-get install ros-indigo-jackal-desktop
sudo apt-get install ros-indigo-jackal-robot
```
Tell the jackal teleop pkg we're using a ps4 controller.
```
echo 'export JACKAL_PS4=1' >> ~/.bashrc
source ~/.bashrc
```
Put the ps4 controller in pair mode by pressing the Playstation and Share button. Pair the jackal with the controller
```
sudo ds4drv-pair
```
NOTE: If you get an error that the controller was paired before, clear the mac address with
```
sudo bluez-test-device remove XX:XX:XX:XX:XX:XX
```
replacing xx's with the address the ds4drv-pair command gave you. Then repeat the ds4drv-pair command.

To test the jackal connection, start the base
## Starting the Teleop
After having paired the controller by following the steps in the General Setup section above, enter the jackal virtual environment by typing:
```
jackal
```
You should now have a (jackal) before your terminal prompt. Start the jackal base
```
roslaunch jackal_base base.launch
```
NOTE: Sometimes the controller_node doesn't find the controller because it looks for /dev/input/joy0 but the dual shock can show up as /dev/input/joy1 or ""/joy2. If this happens kill the control_node by overriding it by launching another controller node that looks in the correct place.
```

``` 
Luckily, clearpath provides a udev rule. Why the jackal control pkg doesn't use it by default - beats me. We'll change it to look in the correct place. We'll point the correct pkg in the right direction
```
roscd jackal_base/launch
```
Edit the 


## Functionality Documentation
On the default jackal, the kernel module hid_generic links the controller as an input. On our custom jackals, the module hid_sony does this. Make sure this module has been loaded, and if not load it. Note make sure the JACKAL_PS4 env variable is set to 1, to ensure the ps4 config file is loaded and not the ps3. 