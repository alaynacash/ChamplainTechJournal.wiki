To begin the installation process, we must first use yum to install the httpd package - _yum install httpd_ and restart once completed. 

## Commands used 
* _systemctl enable httpd_ to enable the server to autostart on boot
* _systemctl start httpd_ to start the service
* _systemctl reload httpd_ to reload the current Apache configuration
* _systemctl restart httpd_ to restart the Apache server.

## Configuring the Firewall
* _firewall-cmd --add-service=httpd --permanent_ to add a firewall rule for port 80 (HTTP)
> * **or** _firewall-cmd --add-port=80/tcp --permanent_ specifies the port instead of service
* _firewall-cmd --add-service=https --permanent_ to add a firewall rule for port 443 (HTTPS)
* _firewall-cmd --reload_ to update the firewall to apply the changes
* _firewall-cmd --list-all_ to see the services that are allowed through the firewall and ports