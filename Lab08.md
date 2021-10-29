## Helpful Links
[Lab Instructions](https://docs.google.com/document/d/1IhIrHa8C-i0TBCYNr-SZd7hZsu24WGMEzNHTdxwwRGI/edit?usp=sharing)

[Lab Submission](https://docs.google.com/document/d/1JnzbrvpOD21xvBl4LtEkKWSqT42KsrZFfBkKuIdx5dc/edit?usp=sharing)

[Lecture](https://docs.google.com/presentation/d/1szHe-EIw8iiyIKU0OrnaIIeRNFOV2ycUpTGDBSUzFB0/edit?usp=sharing)

## Notes from today
* Host-only = Lan
* When closing the systems go in order of: Clients, Servers, FW
>* When powering up: FW, Servers, Clients
* SNAPSHOTS when everything is working the way it should

## Objective of the lab
* Setup a Windows 2019 Server Core machine to act as a file server. Use the command line to perform usual local tasks (change the IP, server name, etc)
* Connect to the new server FS01 from AD01 using RSAT and add File Services

## Useful notes/commands from the lab
**When in doubt RESTART**
* Make sure all Windows systems are on the same timezone
* DHCP services are typically for client systems 
* Before connecting to the domain you have to configure the machine with its DHCP, IP, etc first
* RSAT = Remote Server Administration Tool (Feature not a Role)
* When adding servers in the AD never forget to restart
**CLICK APPLY IF AN OPTION**
* In order to open firewall to manage the File Server
>* netsh advfirewall firewall set rule grou="Remote File Server Resource Manager Management" new enable=yes
* FSRM = File Server Resource Manager

**How to Create a Group Policy to Map the S:\ drive to the \\FS01\Sales share for all users in the group** 
[Helpful Link](https://activedirectorypro.com/map-network-drives-with-group-policy/)
* Open the Group Policy Management Console
* Go to the Users tab you want to create, right click, create GPO in this Domain
* After naming, right click, edit, User config, preferences, drive maps, right click new, mapped drive
* Configure the general tab and dont forget the common tab (have run in logged-on users checked as well as itel-level targeting)
* Reboot