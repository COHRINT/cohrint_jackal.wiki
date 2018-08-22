Chain: MSI -> Gig E Switch -> PoE Injector -> Rocket M2

To Set Up M2:

1. Edit the /etc/network/interfaces 
2. Add:

* allow-hotplug eth0
* iface eth0 inet static
* address 192.168.1.xxx
* gateway 192.168.1.1
* netmask 255.255.255.0

and restart... sudo service networking/network-manager/resolvconf restart 

3. Go to 192.168.1.20
* Disable airMAX if present

Under WIRELESS:

Set to Station
Scan and connect to desired AP [lock]
Under NETWORK:

* Set to bridge
* Test and Apply changes

4. revert /etc/network/interfaces