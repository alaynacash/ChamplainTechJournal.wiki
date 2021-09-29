## Helpful Links
[Assignment Instructions](https://docs.google.com/document/d/1cslr9PHGTZtf9Wnf8yVkbd0O91Q3spboS3TNQmRNPuQ/edit?usp=sharing)

[Assignment Submission](https://docs.google.com/document/d/1Smy8iK3pZ4qWo1v-LOOtYeQsOYwUhUqglnT-4sxnOSg/edit?usp=sharing)

## Goal
Allowing remote access to a known user account like Administrator, root or admin for OpnSense is a terrible idea. It allows an attacker to conduct an exhaustive attack using dictionaries of passwords against these known user accounts. A security best practice is to disable Remote access as root.

## Commands used to secure SSH from remote root access on CentOS

make sure the user can do sudo commands
> visudo
>> under %wheel put - alayna ALL=(ALL) ALL (press i to go into insert mode)
>>> esc, :, wq!

to check if this worked
> su alayna; sudo ls;

in root:
add SSH config files
> vi /etc/ssh/sshd_config
> /permit (to search for PermitRootLogin)
> i (insert mode)
> delete the # in front of PermitRootLogin
> change the yes next to PermitRootLogin to no
>> esc, :, wq!

RESTART SSHD SERVICE
> service sshd restart

to check that we can get in under the user alayna
> ifconfig
> ssh alayna@ipaddress
>> yes
> sudo ls (to make sure we can do sudo commands)

to test if alayna has access to root
> ssh root@ipaddress
>> permission should be denied