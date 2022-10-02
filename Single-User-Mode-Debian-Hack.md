Goal: Edit the settings so we boot without the graphical user interface and set the root password
1. Restart Kali and while rebooting press ```<space>``` to enter boot page
2. Select Kali GNU/Linux by pressing ```<e>``` to enter
* If we wanted to enter recovery mode we would have selected Advanced options and the second option from the top
3. about 18 lines down, edit the line that says ```linux /boot/vmlinuz``` etc
4. Add to the end of this line ```single init=/bin/bash```
* This specifies single user mode rather than multiple and will start up bin/bash upon booting.
5. ```ctrl + x``` to exit settings and reboot
6. When the terminal appears we need to mount the root directory to read only and set the password.
* ```mount -rw -o remount /```
* ```passwd```
