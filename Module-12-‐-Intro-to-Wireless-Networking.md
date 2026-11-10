## Benefits of Wireless Networks

* Increased mobility and collaboration
* Easier network expansion
* Installation Speed and Simplicity
* Scalability. 
* A cost effective networking media for use in areas 	that are difficult or too costly to wire.

## IEEE 802.11 Standard

**The IEEE 802.11 wireless LAN standard defines the following:**
* Physical (PHY) layer
* How the 1’s and 0’s move through the air
* Medium Access Control (MAC) Layer
* Layer 2 addressing and Collision Avoidance

## Wireless Standards

**There are many acronyms for the different flavors of 802.11 WiFi networks, but from a practical perspective - we are interested in:**

* How far can the wireless signal reach
* How much data can the signal send
* Is it backwards compatible with other standards

<img width="1027" height="530" alt="image" src="https://github.com/user-attachments/assets/a6a854ea-3208-43d6-84e9-5870473425c1" />

***

## Wireless Management Protocols

**The wireless management protocols and services are:**

* Authentication- determining if someone is who they say 
* Association – allocating resources to a device
* Data Delivery – ensure date gets to designation 
* Privacy - encryption

**Access Points**

* The access point is a transmit/receive unit (transceiver) that interconnects data from the wireless LAN to the wired network.

## SSID

* SSID’s used to identify what wireless data traffic is allowed to connect to the network. 	
* The access point uses the SSID to determine if the client is to become a member of the wireless network.  
* The term used to describe that a wireless connection has been obtained is called an association. 

## Wi-Fi Channels

**As more and more entities are adding Wifi capabilities**

* the available bandwidth becomes more crowded 
* and the importance of finding a clear channel grows

Wifi channels - 2.4 and 5 GHz

## WI-FI Security- Authentication

WPA2 Authentication:

**Pre-Shared Key (PSK): Password set for the SSID**
* Think WI-FI in a Cafe with the Password on the board

**Enterprise: Integrated with organization directory**
* Think Champ-Student with username/password

## Managing AP- Methods

**Direct Control:**

* Standalone AP’s that are configured independently
* AKA “Fat AP”
* Good for single AP’s/small business/home

**Controller-Based**

* AP’s get their configuration from a central controller
* Central controller is a hardware appliance or VM in the data center
* Great for multi-AP deployments and widely used
* AKA “Thin AP’s”

**Cluster:**

* Newer method
* AP’s connect to each other over the network - form P2P/Mesh
* Make configurations on 1 AP and distributed to others
* No controller
* Great for installations with a few AP’s and relatively simple config

**Controller-Less**

* AP’s get their configuration from a cloud-based service
* Supported by specific vendor- like a “controller in the Cloud”
* Manage through admin portal
* Increasingly popular (Cisco Meraki, Aruba Central…)






