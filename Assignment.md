As done in Lab03, this is the process for setting a static IP address on CentOS Linux:
1. nmtui (from here start using tab to navigate and enter to select)
2. edit the connection
3. click enter on the device name that you wish to edit
4. change the IPv4 from automatic to manual 
5. show the configuration and start inputting the address.
*** DONT FORGET TO ADD THE NETMASK (/24) ON THE SAME LINE AS THE IP ADDRESS (default is 32 bit)
6. input gateway, DNS, and domain controller
7. check on the box that says automatically connect. 
8. OK
9. if you wish to set the system host name as well go back to the first page where we selected 'edit the connection' and select 'set system hostname'
10. when done you can click OK or QUIT
11. must restart the program: in the terminal type 'systemctl restart network' 
12. exit and re log in (you can also useradd a new user from here if root is not preferred. If the new user needs admin privledges type 'usermod aG wheel _username_'
13. check that there is an IP address now (ifconfig)