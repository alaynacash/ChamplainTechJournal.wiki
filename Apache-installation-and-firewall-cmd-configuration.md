To begin the installation process, we must first use yum to install the httpd package - _yum install httpd_ and restart once completed. 

## Commands used 
* _systemctl enable httpd_ to enable the server to autostart on boot
* _systemctl start httpd_ to start the service
* _systemctl reload httpd_ to reload the current Apache configuration
* _systemctl restart httpd_ to restart the Apache server.