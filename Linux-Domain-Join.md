When joining a Linux system to a Domain you have to keep in mind that each Linux system has their own Local credentials (/etc/passwd and /etc/shadow). However, Windows has both Local and centralized AD domain accounts. To join the Domain we leveraged Windows ADDS to consolidate the future Linux accounts. 
First, we need to install realmd
_sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd_

Second, we join the domain
_realm join --user=alayna.cash-adm