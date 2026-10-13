# Why Routing 

**What is a Router** : Routers are devices that transfer packets between different networks.

o Routers inspect the Layer 3 header of packets

o Makes decisions based on the IP network address information in the packet

### Routing is Layer 3

o Builds table of Network IDs and the IP of the next router in that direction

o Inspects packets for NetID of IP address and forwards to next router on the way

o Does not need to know the whole path- just next router

## Routing Tables

**It needs to include** : 

o **Network Address:** The address of a network

o **Subnet Mask:** The subnet mask for that network – so it knows how many bits are in the Net ID

o **Next Hop:** IP address of a neighboring router it can send the packet it to to reach the network

o **Interface:** Which of the routers own physical interfaces it can send the packet out of to reach the Next Hop

It may also contain data on the distance and the preference of route to the destination IP. 


## Default Route or Gateway of Last Resort

o Routers can also add a “Default Route” to their table

o This route will be used by default if the destination network is not in the table

o This is commonly used to send all Internet traffic to ISP

## How are Routing Tables Built

• **Direct Connection:** Automatically added to table

• **Static:**

o Network admins can type them into the router configuration

o e.g.: ip route 192.168.4.0 255.255.255.0 192.168.3.2 FA0/1

o Does not scale well – Imagine having to do that for 100’s of networks on dozens of routers!

• **Dynamic:**

o Use protocols so that the routers can send routing table information to their neighbors! 



