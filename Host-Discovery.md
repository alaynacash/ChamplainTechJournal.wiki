[Lab Submission](https://docs.google.com/document/d/1gvCPsKGSYQTlVI5Wt1PNw-g9f5NUF2UAkh1hmdDes1c/edit?usp=sharing)
## Context
Learning the LOFL (living off the land) technique as well as using tools to enumerate the hosts on our target network 10.0.5.0/24
## Ping
Bash one-liner to ping ips in the range of 10.0.5.2-10.0.5.50. This line sends 1 ping, has a set timeout, looks for unique text, pulls out the IPs, and appends the IPs to [sweep.txt](https://github.com/alaynacash/ChamplainTechJournal/blob/73373dc404f6983f16a492ffa3254f4aa9fc3e13/sweep.txt)
```bash
for IP in $(seq 2 50); do ping -c 1 -W 0.3 10.0.5.$ip | grep "64 bytes" | cut -d " " -f 4 | tr -d ":" | tee -a sweep.txt; done
```
## fping
The following command has the same purpose as the previous ping but using fping. Output file: [sweep2.txt](https://github.com/alaynacash/ChamplainTechJournal/blob/73373dc404f6983f16a492ffa3254f4aa9fc3e13/sweep2.txt)
```bash
fping -g 10.0.5.2 10.0.5.50 | grep "is alive" | cut -d " " -f 1 | tee sweep2.txt
```
## nmap
Using the -sn switch to scan 10.0.5.21, we can see that the host is up
```nmap -sn 10.0.5.21```
Bash one-liner that will conduct an nmap -sn scan of 10.0.5.2-.50 and outputs the list of ips to [sweep3.txt](https://github.com/alaynacash/ChamplainTechJournal/blob/73373dc404f6983f16a492ffa3254f4aa9fc3e13/sweep3.txt)
```bash
sudo nmap -n -vv -sn 10.0.5.2-50 | awk '/Host is up/ {print a }{a=$0}' | cut -d " " -f 5 | tee sweep3.txt
```
## Reflection
I have only used a bash a handful of times which led me to struggle immensely with a large portion of these commands. After many hours of research and troubleshooting, I was finally able to get the outputs. However, I still need much more practice to feel confident. 
