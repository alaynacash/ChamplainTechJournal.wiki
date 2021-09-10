## Helpful Links

[Lab Instructions](https://docs.google.com/document/d/1p_SAaRlDF_noFukhFArUedUR1bblM1nifSaRPDSG1tY/edit?usp=sharing)

[Lab Submission](https://docs.google.com/document/d/1aAalemCxF3ro1Di6Y3LQTnOrSlVPkIslpgbKs4Nnn5c/edit?usp=sharing)

## Notes from today

* Active Directories are used to administer user and computer accounts, groups, contacts, and other objects that are stored in the AD. You are able to create, delete, move, organize, modify, and set permissions of these objects from the Active Directory. However, you can't have an active directory service without having a DNS. If the system doesn't already have a DNS and you setup an AD, Microsoft will install DNS during the AD setup Wizard. 
* DNS is the domain name server which is constructed of zones and records. The most common record is the A (address record) which is a part of the forward lookup zone meaning that it takes a name and turns it to an IP address. Another common record is the PTR (pointer record) which is a part of the reverse lookup zone meaning that is takes the IP address into a name. 

## Reflection on Lab
This lab was consisted of three parts, the Server 2019 setup, DNS, and joining the domains.

Phase 1:
* By using Server Manager we were able to change the IP addresses and DNS address of the Ethernet adapter, change the time and computer name, install the ADDS role under Manage at the top bar, & promote the server to a domain controller

Phase 2:
* When signing into our Domain Administrator account we added a DNS record, used DNS Manager to add a new Forward Lookup Zone, a Reverse DNS, & create named domain users, 

Phase 3:
* We joined the wks01 to the new domain.
