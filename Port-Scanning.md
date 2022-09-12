[Port Scanning 1 - Lab Submission](https://docs.google.com/document/d/17mEnDJs_lPGxTNWFqYKQ9UHe8e5aw0-plvvPSO0mi_I/edit?usp=sharing)

[Port Scanning 2 - Lab Submission](https://docs.google.com/document/d/1g8JP7lXLlBSz7KMcckpELwsFVqWj4r5X0Z0AToB9mTE/edit?usp=sharing)

## Multi host and multi port
Using [sweep.txt](https://github.com/alaynacash/ChamplainTechJournal/blob/94a3dd79a6e406b06d66dc0011134b5bb4b01aa0/sweep.txt) and [mytcpports.txt](https://github.com/alaynacash/ChamplainTechJournal/blob/94a3dd79a6e406b06d66dc0011134b5bb4b01aa0/mytcpports.txt) alongside the bash script of [portscanner.sh](https://github.com/alaynacash/ChamplainTechJournal/blob/94a3dd79a6e406b06d66dc0011134b5bb4b01aa0/portscanner.sh) I was able to accomplish a multi host and multi port scan. 

## NMAP
> -sV

Attempts to determine the version of the service the port is running on

> -A

Enables OS detection, version detection, script scanning, as well as traceroute

> -p

Used when scanning for a specific port. Can do a range using a hyphen, a list of specific ports using commas, or just one

> -O

Remote OS detection using TCP/IP stack fingerprinting

**Examples**

```sudo nmap 10.0.17.141 -p 1-6000```

```sudo nmap 10.0.17.141 -p 139,445,3389```

```sudo nmap -sV -A -O 10.0.17.141 -p 3389```

## Reflection
I enjoyed discovering the different typed of information we are able to gather from a single command. I got confused about whether -A was able to enable all four aspects but it is clear now how to effectively use nmap and its switches. 