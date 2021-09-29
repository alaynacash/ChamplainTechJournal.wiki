## The following are the commands used in this lab

To add a user (fred)
> sudo -i, useradd fred, passwd fred

To look at fred's directory
> ls -ld /home/fred
>> the first letter is what it is: d = directory; the next three letters are the permissions for the owner of the file (fred); the next three are the group permissions; last three are the permissions of other. 

To add a group called Marketing and add users to it
> groupadd marketing; usermod -aG marketing bob; usermod -aG marketing fred

To create a directory to apply directory
> mkdir /marketing; ls -l /

To become a user from root
> su - fred

To apply the marketing group to the marketing directory
> chgrp marketing /marketing

To change the permissions
> chmod g+w /marketing/ (the g stands for group. If you want to change the permissions of users use u, of others use o) (the w stands for write. change it to x for execute or r for read. You may also use multiple at once) (if you are trying to delete permissions use a - instead of +) ; ls -ld /marketing (to make sure that users can now write)

Changing fred to owner on the file newproducts.txt
> chown fred /marketing/newproducts.txt