Power Overview:
```
-Power within the Jackal is distributed by the User Power Board (UPB) in either 5V, 12V, or battery voltage (26V). 
*Insert Image of UPB*
```
- Open a browser and go to 192.168.1.20 . NOTE: some browsers may indicate a certification error. If using firefox, click on 'Advanced' and follow the instructions [here](https://support.mozilla.org/en-US/kb/error-codes-secure-websites) with the specific error. Proceed if you get a webpage similar to:

[[/images/airOSLogin.png]]

Enter the login information below, set the country, check the AGREE box and Login.  
**username**: ubnt  
**password**: ubnt  

- We will now edit a few configurations on the M2
  - In the first tab (to the left of main) : set airMAX priority to 'None' if not already so. Click 'Change'
  - In WIRELESS : do the following
    1. Set 'Wireless Mode' to 'Station'
    2. Next to SSID, click 'Select'
    3. Click the bubble next to the correct SSID. Scroll to the bottom and click "Lock to AP"
    4. Next to WPA Preshared Key: enter password to SSID
    5. Click "Change" at the bottom  (neglect the blue tab, prompting to apply changes for a second)
  - In NETWORK : set the 'Network Mode' to 'Bridge'
  - Now in the blue section below the tabs click 'Apply'  
NOTE: you may lose connection as the device reconfigures itself, just wait and reload the page a few seconds later. Once the page returns, proceed. 
  - In MAIN : Double check that you are connected to the correct network
- Close your web browser
- Comment out the additions we made to /etc/network/interfaces
- Reboot and attempt to ping google.com