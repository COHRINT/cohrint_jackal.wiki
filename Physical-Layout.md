Power Overview:

- Power within the Jackal is distributed by the User Power Board (UPB) in either 5V, 12V, or battery voltage (26V). 

- There are 4, 4-pin Molex mini fit Jr. connectors on the UPB, however the pin layouts are not identical between them. As depicted below, the series of 3 connectors on the right have the pin configuration as shown. The fourth connector on the left has 2 ground pins and 2 battery voltage pins. Failure to map voltages and ground correctly here could lead to a short that damages critical components. 

![](https://github.com/COHRINT/cohrint_jackal/blob/master/images/UPB.png)
Powered Components: 
![](https://github.com/COHRINT/cohrint_jackal/blob/master/images/JackalTrayLayout.png)

- **Rocket M2** - The Rocket M2 requires 12V over PoE in order to operate. This power is provided by the UPB through through a mini fit Jr. connector that terminates in a DC barrel jack. This jack is connected to a ethernet dongle that where the power provided by the UPB is provided to the M2 via an ethernet cable and additionally the network connection established by the M2 is portedd to the Gig Ethernet switch. 

- **Gig Ethernet Switch**
- **DC/DC NUC board**

Connection to Base:

- The connection from the MSI computer of the Jackal to the base is via a single micro USB cable from the MSI to the MCU board on the base of the Jackal. This connection facilitates all ROS move_base commands to the motors as they are published.

Misc:

- The Rocket M2 is connected to the existing antennae of the jackal via RF cables. The M2 doesn't strictly require this to function, but the range of the network connection would likely be diminished without this. 