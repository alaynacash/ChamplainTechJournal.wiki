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
To learn more about the syntax and what other IDs may indicate check out this [link](https://www.cyberciti.biz/faq/understanding-etcshadow-file/)

After successfully escalating permissions you are able to dump the entries within the /etc/shadow file using ```tail -n /etc/shadow``` 
or if you would like to retrieve the latest 3 entries, ```tail -n 3 /etc/shadow```
. 
### Unshadow & John the Ripper
Before using John the Ripper we need to make sure the hashes are in a format that the tool will be able to use. To do this, we used the files transferred onto our kali from peregin's ```/etc/shadow```
and ```/etc/passwd```
and used the following command ```unshadow etcpasswd.txt etcshadow.txt > unshadowed.txt```
. You are then able to ```cat```
 the contents of unshadowed.txt to ensure that the command ran properly

When using john the ripper, we ran the following command to run the contents of ```unshadowed.txt``` 
across the list of words within ```rockyou.txt``` 
using ```john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt```

### Hashcat
After reverse engineering the shadow file using python we used the following hashcat command to crack the hashes ```hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt smalllist.txt```

With this command the cracked hashes will appear within the cracked.txt using the unshadowed file created earlier with the ```unshadow```
command and a wordlist we manually created with potential passwords. 
> ```-m 1800```
indicated the method/algorithm that produced the has

>```-a 0```
represents a dictionary attack

>```-o cracked.txt```
is the output file for the cracked passwords

### Reflection
Within lab 6.1 (which can be found within the week 6 module page of the Eth.Hack wiki page) I struggled to understand the context and purpose of the python commands used to reverse engineer. I am still fuzzy on what exactly it does behind the scenes but I understand it enough to be able to replicate it in the future when needed. I have a positive outlook on the password generators and managers after further use during this lab. I have thoroughly enjoyed learning about the various kali tools suck as Medusa, Hashcat, and JrT while using /seclists and rockyou.txt. This whole experience has been very positive. 