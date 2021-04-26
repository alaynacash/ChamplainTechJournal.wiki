Helpful Notes:
filtered netstat -tupan
> netstat -tupan | grep _first two octets of desired IP_

In the netstat, next to the IP, there is a colon and 5 digits. These five digits are the port number that we will then use in Wireshark as a filter. In the filter tab put 
> tcp.srcport==_portnumber_

To follow the tcp stream in Wireshark right click on a line go to follow, tcp stream, and you will see the give and take between client and server. 

## Resources
Lab Instructions:https://docs.google.com/document/d/11TadxCX3O-bsDiPio8DHeX05Fphrx73l4_HzXxyei4Y/edit?usp=sharing

Lab Turn-in: https://docs.google.com/document/d/1BXzTwCYSb5_WCuHQycPcECZ0rWnf6e_gwUqDeGvNaXc/edit?usp=sharing

 