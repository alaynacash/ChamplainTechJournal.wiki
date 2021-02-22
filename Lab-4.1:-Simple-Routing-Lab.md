Our goals for this lab were to 1. Observe the Layer 2 header changes as a packet crosses a router & 2. Recognize the role of the default gateway. We started by assigning the PCs certain IP addresses and subnet masks by left-clicking on the PC, going to Desktop, IP Address, and manually typing in the desired addresses. We then left-clicked on the PCs and instead of going to desktop, we went to config, settings in order to change the gateway IPs (Screenshot 1). Next, we changed the IP configurations on the switch itself by left-clicking, going to config, choosing the interface we want to change, and typing in the IPv4 addresses (Screenshot 2). In order to make sure it was all working properly we left-clicked on PC0, desktop, command prompt, and pinged the IP addresses of both PC1 and PC2 (Screenshot 3). The next steps were in the simulation mode. We started the simulation, clicked on 'Show All/None' and then 'Edit Filters', and checked the ICMP box in the IPv4 tab. Finally, we pinged PC1 from PC0 and took note of the source and destination MAC addresses.

## Screenshots
1. How to change Gateway IP
![image](https://user-images.githubusercontent.com/71041798/108765980-883d7900-7522-11eb-80a7-9a67b24565b9.png)

2. How to change Switch IP and Subnet Mask
![image](https://user-images.githubusercontent.com/71041798/108766193-d5214f80-7522-11eb-9184-35943afe77d4.png)

3. Successful Pings from PC0 to PC1 and PC0 to PC2
![image](https://user-images.githubusercontent.com/71041798/108766300-f71ad200-7522-11eb-9eda-2af5ae98b134.png)

4. Simulation Mode
![image](https://user-images.githubusercontent.com/71041798/108766366-1285dd00-7523-11eb-9789-a826f8bade0b.png)
![image](https://user-images.githubusercontent.com/71041798/108766418-23cee980-7523-11eb-9405-4fc366810aa4.png)






