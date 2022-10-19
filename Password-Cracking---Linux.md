## Password Cracking
This page will cover how to grab password hashes, the meaning behind the format of a shadow file, how to use unshadow, john the ripper, and hashcat
### /etc/shadow
In Linux, passwords are stored within ```/etc/shadow```
in a hashed and salted format. This format consists of ```user```
```:```
```Password($id$salt$hashed)```
```:```
Date of the last password changed in Unix time ```:```
Minimum number of days between password changes ```:```
Maximum number of days the password is valid ```:```
The number of days before the password expires ```:```
The number of days after the password expires that the account is disabled ```:```
Date of expiration of the account 

The ```Password```
Will begin with an ID such as ```$1$```
which indicates that the hash is MD5 or ```$6$```
which will indicate a SHA 512 and ```$5$```
being SHA 256

After successfully escalating permissions you are able to dump the entries within the /etc/shadow file using ```tail -n /etc/shadow``` 
or if you would like to retrieve the latest 3 entries, ```tail -n 3 /etc/shadow```
. 
### Unshadhow & John the Ripper
Before using John the Ripper we need to make sure the hashes are in a format that the tool will be able to use. To do this, we used the files transferred onto our kali from peregin's ```/etc/shadow```
and ```/etc/passwd```
and used the following command ```unshadow etcpasswd.txt etcshadow.txt > unshadowed.txt```
. You are then able to ```cat```
 the contents of unshadowed.txt to ensure that the command ran properly

When using john the ripper, we ran the following command to run the contents of ```unshadowed.txt``` 
across the list of words within ```rockyou.txt``` 
using ```john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt```
