## Helpful Links

[Lab Instructions](https://docs.google.com/document/d/125Ow1J6dk_h_MnZB4vrpCgLh4LokoBaU-RCKISzvHsY/edit?usp=sharing)

[Lab Submission](https://docs.google.com/document/d/1VLCYlJMvqoT9wZsXLjllMFbwH0ew8DAd8VoktHitle4/edit?usp=sharing)

[Lecture](https://docs.google.com/presentation/d/1tbjtxB8XNflB8mrTzDlgg39XqB0BD57dqJx0N32dLtY/edit?usp=sharing)

## Notes from today
* Open Source technology is important because it can be a major source of innovation, community approach, good approach to developing emerging standards, and enterprise customers are asking for it. 
* Linux was a capstone project for a guy by the name of Linus who made an INUX == Linux.
* IoT has bad security because the smarter the device, the worse the idea.
* The role and function of any OS is:
> * Application platform
> * Hardware moderator
> * Data storage
> * Security
> * Connectivity
* The roles of Linux
> * Server
>> * NFS, OpenSSH, HTTPS, NIS, DNS...
> * Network Appliance
>> * Firewall
>> * IDS
> * Desktop Environments
>> * Gnome, Cinnamon
>> * XFCE
>> * KDE

## Useful Commands
nmtui
> to open up NetworkManager TUI 

ping -n 1 dhcp01-alayna (used in ad01)
> ping the dchp server with a limited number of pings (1 in this case)

hostname

ssh alayna@dhcp01-alayna (used in dhcp01)
> uses SSH (secure shell) to manage linux systems remotely  

man hier
> shows the manual page and what each directory in the file hierarchy is used for

~ 
> shortcut to go to the home directory 

groups
> shows the groups the user is assigned to. in dhcp the wheel group is analogous to the Admin group in Windows

sudo -i
> to become root for an extended time

exit
> used to exit the root shell from the previous command 

history | head -n 10
> shows the first 10 commands that are recorded in the history file

cat .bash_history
> shows the bash history

echo "" > .bash_history
> is a way to clear the bash history by replacing everything inside with a an empty statement

# Three helpful Linux commands not used in the lab 
rmdir
> the complete opposite of mkdir. rmdir allows you to delete a specific folder

mount
> used to mount a new partition or a directory

mv
> instead of cp (copying a file) there are times when you just want to move it. 

## Recap

We started off networking the dhcp01 environment through CentOS by setting its addresses, changing its hostname, and adding a privileged user. We then did a networking test to see if we were able to ping systems inside of the 10.0.5.0/24 and outside of the WAN network. Next, we added A and PTR records for dhcp01 to the DNS configuration on ad01 using Lab02 as a reference. Using wks01 we successfully pinged dhcp01's hostname. To test the remote access from ad01 we had to have a successful ssh session from wks01 (from dhcp01 we pinged ssh AlaynaCash@dhcp01-alayna). We then learned different ways to view history such as cat .bash_history (if unable to view the history it was helpful to logout of ssh and log back in).




