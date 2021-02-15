In this lab, our goals were to understand how ARP is used between hosts on a LAN, recognize the basic flow of ARP, and identify the role of broadcasts with ARP. We began the lab by looking into the source and destination MAC addresses of the ping of my computer's default gateway. I then looked into and studied the ARP replies and requests. The next step was to do the same browsing but after pinging a neighbor's IP address instead of my own. Last but not least I pinged Google's public DNS server (8.8.8.8) and looked into the same information: request and replies. However, we also looked into whether or not the MAC address and the DNS server are discernable. Many times in this lab we had to dump the arp cache which was completed by using the command: sudo ip -s neigh flush all. Other commands we had to use were arp -a (to read our arp cache and find my default gateway address) and ping (to know if an address was active), the rest was inside of Wireshark. At one point in the lab, we had to figure out how to filter Wireshark so that it would only show the ARP instead of both ARP and ICMP which was achievable by typing in the search bar at the top 'arp' and hitting the arrow on the right. 

## Articles
[[Source and destination MAC address of personal gateway ping]]

[[ARP reply packet indicating the MAC address of personal gateway]]

[[ARP traffic relating to the neighbor system]]

