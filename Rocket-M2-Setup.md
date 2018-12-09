Chain: MSI -> Gig E Switch -> PoE Injector -> Rocket M2

To Set Up M2:

1. Edit the /etc/network/interfaces 
2. Add:

* allow-hotplug eth0
* iface eth0 inet static
* address 192.168.1.xxx
* gateway 192.168.1.1
* netmask 255.255.255.0

Make sure that both the computer has a connection with the switch or router. You should see a orange light on the RJ-45 connector of the computer. If there is no orange light, the error is in hardware, double check that everything is connected. Proceed if you see you see an orange light.

$ sudo service restart networking restart
$ sudo service network-manager restart
$ sudo service resolvconf restart

3. Open a browser and go to 192.168.1.20 . NOTE: some browsers may indicate a certification error. If using firefox, click on 'Advanced' and follow the instructions [here](https://support.mozilla.org/en-US/kb/error-codes-secure-websites) with the specific error. Proceed if you get a webpage similar to:

(insert image)

Login information:  
us: ubnt  
pw: ubnt  

* Click on the tab left of MAIN and set airMAX priority to None if not already so. Click Change

Under WIRELESS:

Set tWireless Mode to: Station  
On SSID click 'Select'  
Click the bubble next to the correct SSID, scroll to the bottom and click "Lock to AP"
Next to WPA Preshared Key: enter password to network
Click "Change" at the bottom  
Under the NETWORK tab, set Network Mode to 'Bridge"
You may lose connection as the device reconfigures itself, just wait on the same screen, and reload the page a few seconds later. Once you get connection again, click "Apply"  
Click back to the MAIN tab and double check that you are connected to the right network 

4. revert /etc/network/interfaces