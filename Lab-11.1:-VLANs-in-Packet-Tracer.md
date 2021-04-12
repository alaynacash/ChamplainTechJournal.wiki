## Goals
* Demonstrate need and impact of VLANs on networks
* Recognize the distinction between logical and physical switching
* Determine the difference between Trunk and Access ports
* Configure a switch to support multiple VLANs
* Configure switch access ports
* Configure switch trunk ports

## Creating VLANs on a switch
In order to create a VLAN on a switch, you will need to go into the switches config tab, VLAN database, and add the VLANs number and name. In this lab, it was as simple as adding 10 as the number and ENG as the name, 20 and MKT, and 30 and ACT. 

## Configuring an interface as an Access port VS as a Trunk port
When configuring the interface, it will always be an access port if it is connecting to the PCs/VLANs. We made FastEthernet 0/1 be VLAN 10 (ENG), FastEthernet 0/2 be VLAN 20 (MKT), and FastEthernet 0/3 be VLAN 30 (ACT). However, a trunk port is to connect switches to other switches. To do this you need to go into the config tab (similar as when configuring the access ports) and go down to GigabitEthernet, change access to trunk, and make sure the VLANs are all selected. for Switch 2 (the middle of the three) we had to change GigabitEthernet 0/1 as well as GigabitEthernet 0/2 since it was connected to two different switches. 

## Resources
Lab instructions: https://docs.google.com/document/d/1jG4Mz3ubLN0vbNE4xRqSiEnwfKQPelNKaSGNUHpbGtQ/edit?usp=sharing

Lab turn-in: https://docs.google.com/document/d/13s2aDBUo91trYrK9HlMoQHfVAyrM18_oAgC_TXspTrY/edit?usp=sharing
