# Local Area Network (LAN)

**LAN HUB** : layer 1 hub broadcast the received packets to all the devices. 

**LAN Switch** : layer 2 devices which will inspect packets for mac address in order to send the received packet to the destination host. 

**Switches store all the MAC Address and Port information in a lookup/CAM/MAC table.**

## Address Resolution Protocol (ARP)

**ARP is used to map the logical network(IP Address) to a physical address(MAC Address) on a LAN.**

### Lab 3-1 - ARP Observation

**In this lab we looked at the ARP broadcast and how to identify the MAC address of the network devices.** 

**Useful Commands :**

sudo ip -s -s neigh flush all / arp -d - Clear the arp cache


**Problems during the LAB : N/A**


LAB Document Link : 

https://docs.google.com/document/d/1daXn47BBWSDNXQCIicEj4ljXtUsKcZDD-RshADiIyPw/edit?tab=t.0


