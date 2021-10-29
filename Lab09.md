## Helpful Links
[Lab Submission](https://docs.google.com/document/d/1PzFsJ1wJLUScMC0vNfKwWhpBcfX2lUiKzpf08h0ZMfY/edit?usp=sharing)

## Notes from today
* Triage/stop the bleeding
* DHCP - assign IP and wks using this
* Configure static IP - manually assign IP
* 2131 - RFC DHCP 

## Objective of the lab
This task will require you to add a server role to FS01, as well as a remote management feature to the server you are using to manage FS01. 

Remember, a short term work around for systems that depend on DHCP is to give them a temporary static IP address, particularly if the affected user is your boss, Alice.

## Useful notes/commands from the lab
* When adding roles and features don't forget to add the ad01 - feature DHCP server tools so you can then go into the DHCP manager from AD

## How to configure the Windows DHCP Server and any management components that were required for this lab.
We used the Server Manager to install the role on the remote core server. To do this we went to manage in AD; add roles and features and went from there. First we went into the Server Selection tab, selected, FS01 and added the server roll DHCP Server. under Confirmation we checked the box to restart the server and installed. When the installation is complete go to the flag next to manage and complete the DHCP configuration. We then went back into manage and added features to the ad02 instead of fs this time. Under features we added DHCP Server tools.
Now that the tools necessary are installed we went to tools, DHCP and under IPv4 we added a scope. The scope of the IPs was from 10.0.5.150 to .175 with a length of 24. With a default Gateway of 10.0.5.2 and an IP address of 10.0.5.6 we had successfully completed the DHCP setup.