The Jackals in the lab should already be configured to run on the Aspen-Vicon wifi network. Connecting to one of them is as follows:
1. Turn on and SSH into the Jackal (Can find the IP using `nmap -sP 192.168.20.*`)
2. Get the IP address of your local machine, and run the following lines of code in your terminal:
```
export ROS_MASTER_URI:=<ROS master IP>
export ROS_IP:=<Your machine's IP>
```
3. In the Jackal, you are essentially going to do the same thing. The code above is encapsulated in a script called `network.sh`, in which it takes two arguments: the first being the last three digits ROS master's IP address, and the second being the last three digits of the Jackal's IP.
4. In the Jackal, run the `startup.sh` script. If you're using the ASPEN lab, add the argument `aspen` when you run the startup script.

### Connecting the controller
In order to connect the PS4 controller to your computer and have it control the Jackal over ROS, connect the controller via USB to your computer or pair it via Bluetooth, and follow the instructions in the [teleoperation](https://github.com/COHRINT/teleoperation.git) repository.

If you need to connect the controller to the Jackal itself via bluetooth, follow the instructions found on the [Clearpath Jackal](http://www.clearpathrobotics.com/assets/guides/foxy/jackal/JackalControllerPairing.html) page.