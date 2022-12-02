# Assignment F.1
Building an environment where we are able to investigate malware, vulnerabilities, and practice penetration testing in a controlled lab environment. 
## Milestone 1 - VMWare and Kali
* Creating a Kali base VM using a NAT Network & Kali Linked Clone called kali-lab
## Milestone 2 - vyos
* Create a Base snapshot of vyos-base and a Linked Clone from the snapshot called vyos-lab
* Change eth1 to VMNET5 on the lab VM

Within the configure:
> ```show interfaces```

> ```delete interfaces ethernet eth1 hw-id```

> ```delete interfaces ethernet eth0 hw-id```

Other Commands used to configure and set interfaces, gateways, and static routes:
> ```configure```

> ```set interfaces ethernet eth0 address '192.168.229.10/24'```

> ```set interfaces ethernet eth0 description 'Nat on VMware Host```

> ```set interfaces ethernet eth1 address '10.0.5.2/24'```

> ```set interfaces ethernet eth1 description 'VMNET5-RANGE```

> ```set protocols static route 0.0.0.0/0 next-hop 192.168.229.2```

> ```set service ssh listen-address '192.168.229.10'```

> ```set system name-server '192.168.229.2'```

> ```set service ssh listen-address 192.168.229.10```

> ```commit```
```save```

## Milestone 3 - centos target
* create the base image, clear out UUIDS and all MAC addresses, install the vmware tools on centos-base (need to go back and try again), create a linked clone based off of snapshot, and configure DHCP on vyos. 

### DHCP Configuration (vyos)
> ```configure```

> ```set service dhcp-server global-parameters "local-address 10.0.5.1;"```

> ```set service dhccp-server shared-network-name DHCPPOOL authoritative```

> ```set service dhccp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 default-router "10.0.5.2"```

> ```set service dhccp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 domain-name "range.local"```

> ```set service dhccp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 lease "86400"```

> ```set service dhccp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 range POOL1 start "10.0.5.50"```

> ```set service dhccp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 range POOL1 stop "10.0.5.100"```

> ```commit```
```save```

Keep in mind that a DNS server is no required in DHCP settings 

## Milestone 4 - VPN connectivity to the target network
### On Kali
Installing Wireguard and creating keypair
> ```sudo apt install wireguard```

> ```cd /etc/wireguard```

> ```umask 077```

> ```wg genkey | tee privatekey | wg pubkey > publickey```

Creating default keypairs on vyos
> ```generate pki wireguard key-pair```

> ```configure```

> ```set interfaces wireguard wg0 private-key <copy in the privatekey>```

Create a peer for 10.0.99.100 on vyos
> ```set interfaces wireguard wg0 address "10.0.99.1/24"```

> ```set interfaces wireguard wg0 peer alayna.cash allowed-ips "10.0.99.100/32"```

> ```set interfaces wireguard wg0 peer alayna.cash public-key <copy in the pubkey>```

> ```set interfaces wireguard wg0 port "51820"```

> ```commit```
```save```
```exit```

> ```show interfaces wireguard wg0 public-key```

When configuring /etc/wireguard/wg0.conf keep in mind that the privatekey is from the kali box whereas the public key is the server's public key as provided from the vyos previously in the lab. 

### Reflection
When completing the last deliverable (ssh into centos from kali) I was continuously getting timing-out errors. While troubleshooting my computer would overpower and crash all of the VMs simultaneously. I believe the issue comes from a mistake when installing the VM tools in the centos base. However, each time I try to fix the error it crashes. After troubleshooting and triple checking I realized I had the wrong key in my kali system (kali needed vyos and vyos needed kali). All worked smoothly otherwise. 