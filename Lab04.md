## Helpful Links
[Lab Instructions](https://docs.google.com/document/d/1xNNudD7ch0pSXqaX4MQz4uvHGico4nzwpXnDekzWbws/edit?usp=sharing)

[Lab Submission](https://docs.google.com/document/d/1wKIHMVtiTwrBOqwQrRhldsVePdp1LmZyUH8eFFN9ZcA/edit?usp=sharing)

[Lecture Slides](https://docs.google.com/presentation/d/1fBdD42umKZPcOUNa4MJs64GAV8TXz0Zz77XagBbn6rQ/edit?usp=sharing)

[DHCP Commands](https://www.brennan.id.au/10-DHCP_Server.html)

## Notes from today
* 67/UDP = destination port of server
* 68/UDP = destination port of client

**DORA **= Discover, Offer, Request, Acknowledge

**Scope **= Range of IPs a DHCP server can lease out

**Lease** = Temp assignment of IP for DHCP client managed by DHCP server

**BOOTP**

## Useful commands used in the lab

sudo yum install dhcp
> y

vi /etc/dhcp/dhcpd.config (DONT FORGET SEMICOLONS)
> subnet 10.0.5.0 netmask 255.255.255.0{
>> option routers 10.0.5.2;
>> option subnet-mask 255.255.255.0;
>> option domain-name "alayna.local";
>> option domain-name-servers 10.0.5.5;
>> range 10.0.5.100 10.0.5.150;
> }

SAVE AND QUIT

start DHCP 
> systemctl start dchpd
> enable dhcpd

configuring the firewall to allow incoming DHCP requests
> firewall-cmd --list-all
> firewall-cmd --add-service=dhcp --permanent
> firewall-cmd --reload
> firewall-cmd --list-all


## 3 other items related to DHCP and their wireshark capture packets
**DHCP relay agent** 
> any host that forwards DHCP packets between clients and servers. Relay agents are used to forward requests and replies between clients and servers when they are not on the same physical subnet.
> in wireshark in the DHCP Discover capture you are able to find the relay agent IP address

**DHCP fingerprinting**
> a technique for identifying the requester of the DHCP lease. It is linked to getting an IP address on a network. DHCP fingerprinting is performed through the analysis of the DHCP exchanged frames and their content.
> found in the DHCP request packet wireshark under option vender class identifier.

**BOOTP** [Helpful Link](https://wiki.wireshark.org/DHCP)
> It allows a client to find its IP address and the name of a load file from a server on the network. A client uses BOOTP to find this information without intervention from the user of the client.
> Wireshark captures DHCP Discover, under Bootstrap Protocol you can find all of the Bootp flags