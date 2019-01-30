Power Overview:

- Power within the Jackal is distributed by the User Power Board (UPB) in either 5V, 12V, or battery voltage (26V). 

- There are 4, 4-pin Molex mini fit Jr. connectors on the UPB, however the pin layouts are not identical between them. As depicted below, the series of 3 connectors on the right have the pin configuration as shown. The fourth connector on the left has 2 ground pins and 2 battery voltage pins. Failure to map voltages and ground correctly here could lead to a short that damages critical components. 

![](https://github.com/COHRINT/cohrint_jackal/blob/master/images/UPB.png)

Powered Components: 

![](https://github.com/COHRINT/cohrint_jackal/blob/master/images/JackalTrayLayout.png)

- **Rocket M2** - The Rocket M2 requires 12V over PoE in order to operate. This power is provided by the UPB through through a mini fit Jr. connector that terminates in a DC barrel jack. This jack is connected to an ethernet dongle (connectors: 2x ethernet 1x DC barrel jack). The power provided by the UPB to the M2 is connected via the DC barrel jack and terminated in an ethernet cable to the M2. Additionally the network connection established by the M2 is ported to the Gig Ethernet switch via the second ethernet connector on the dongle. 

- **Gig Ethernet Switch** - The ethernet switch requires 5V terminating in a DC barrel jack that is provided by the UPB. 
- **DC/DC NUC board** - The DC/DC converter board receives battery voltage (26V) from the UPB and converts it to 19V to be supplied to the MSI. The pin configurations for both the power in and out are different from those on the UPB and are clearly marked on the board. Additionally, the Switch labelled '1' on the board must be set as 'on' in order to get 19V out, without this the board will default to 12V out. 
- **Additional Components** - Other components on the Jackal such as the Gladiator IMU or the GPS require power over USB. this is supplied either directly via the MSI or from a USB hub.

Connection to Base:

- The connection from the MSI computer of the Jackal to the base is via a single micro USB cable from the MSI to the MCU board on the base of the Jackal. This connection facilitates all ROS move_base commands to the motors as they are published.

Misc:

- The Rocket M2 is connected to the existing antennae of the jackal via RF cables. The M2 doesn't strictly require this to function, but the range of the network connection would likely be diminished without this. 