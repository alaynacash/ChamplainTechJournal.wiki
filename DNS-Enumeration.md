[Lab Submission](https://docs.google.com/document/d/18YRhYSpJljKpg-tyk75GCmTrTfxz0uBFdJDWHf6kyZc/edit?usp=sharing)

### Dns Reverse Lookup
> ```dig axfr 10.0.5.22```

Script that takes a network prefix and a specific DNS server in which to perform a lookup (with a /24 network).

[dns-resolver.sh](https://github.com/alaynacash/ChamplainTechJournal/blob/eafa2d7677ec7c5b259cb25fb1aa2fbe58e7e1b5/dns-resolver.sh)

### Using nmap to find DNS servers. 
This will skip host discovery, use grepable output to send results to dns-servers2.txt, only scan for a single TCP port across 10.0.5.0/24, and only report "open" ports. 
> ```sudo nmap -Pn --open 10.0.5.0/24 -p 53 -oG``` [dns-servers2.txt](https://github.com/alaynacash/ChamplainTechJournal/blob/c0d1c1b0c2a5a76d6139041569058f92b9ccc3e7/dns-servers2.txt)

> ```cat``` [dns-servers2.txt](https://github.com/alaynacash/ChamplainTechJournal/blob/c0d1c1b0c2a5a76d6139041569058f92b9ccc3e7/dns-servers2.txt)``` | grep -oP '(?<=Host:).*(?=Status)' | tr -d "()"```

### Reverse lookup with nmap
sing -sL (list targets) while specifying DNS server, have a simplified output of just the hostname and IP
> ```sudo nmap -sL 10.0.5.0/24 --dns-servers=10.0.5.22 | grep "(" | awk '{print $5,$6}' | head -n -1 | tail -n +2```

### Zone transfer
[Helpful Link](https://digi.ninja/projects/zonetransferme.php)
Attempting a zone transfer
> ```dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt``` 

> ```dig axfr @nsztm2.digi.ninja zonetransfer.me >> zt.txt```

Parsing [zt.txt](https://github.com/alaynacash/ChamplainTechJournal/blob/eafa2d7677ec7c5b259cb25fb1aa2fbe58e7e1b5/zt.txt) to give just hostname and the associated IP address
>```cat zt.txt | grep -E '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' | awk {'print $1"."$5'} | grep -v ";"```

## Reflection
I had a hard time completing this lab from start to finish. I learned persistence over anything else. However, DNS-related I learned how much information we can gather as well as how to filter out unnecessary information to make it easier on the eyes and easier to comprehend. 