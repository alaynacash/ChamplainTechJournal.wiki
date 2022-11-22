## SUID
To discover the SUID for a document you can use ```stat *document*```
and locate the numerical number beside ```Access:```
or calculate by using the ```ls -l *document*```
. Linked [here](https://www.redhat.com/sysadmin/suid-sgid-sticky-bit#:~:text=Commonly%20noted%20as%20SUID%2C%20the,use%20an%20uppercase%20S%20here.) is a helpful document for such calculations.
* Read permissions == 4
* Write permissions == 2
* Execute permissions == 1

You will then add up the value for the user's permissions, group's, and other's separately and place all values side by side (do not add up. For example, if users is 6, groups is 5, and others is 0, the value is 650). 

## Find
To find all SUID programs across the local system you use ```find / -perm /4000 2>/dev/null```
This will also work when ssh within another system.

In order to find a world writable file on my local box I used the following ```find / -perm -o+w -type f 2>/dev/null```
. However, within another box when I wanted to filter out the /sys and /proc outputs I used the following: ```find / -perm -o+w -type f -not -path '/sys/*' -not -path '/proc/*' 2>/dev/null```
