## Goals
Review basic router and switch configuration.
Enable RIPv2 on a router.
Advertise networks using RIPv2.
Observe and inspect RIPv2 Packets

## Reflection
When configuring RIP v2 on Cisco, there are two different ways to do so. In this lab we were instructed to go to the routers Command Line and use the following commands: enable; conf t; router rip; version 2; network 192.168.30.0; network 10.10.20.0. These commands directed us to the RIP and then added networks to the version 2 RIP. After testing the pings of the networks we needed to look at the routes that the networks took in order to ping each other. To do so we went back into the Command Line, exited out of configuration mode, and then used the 'show ip route'. Luckily I was able to do it correctly the first time around so I didn't need to troubleshoot any of the IPs or networks in the RIP. However, when going into simulation mode, I was unable to find my 'edit filters' button to make sure it would only track the RIP. After a while of clicking around and looking up youtube videos I finally decided to press the minimize simulation window button and it popped up, allowing me to change the filters. 

## Resources

Lab instructions:
https://docs.google.com/document/d/1V3hOsqQfuSCMHB_GE3r-smEujz8R1HszIa3gT90FViI/edit?usp=sharing

Lab Turn-in: 
https://docs.google.com/document/d/1SowCaANRsdYgQIyDhOhEB2hWloEb4JnfWlDU8lkxSc4/edit?usp=sharing