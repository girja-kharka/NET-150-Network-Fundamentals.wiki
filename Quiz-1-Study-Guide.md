# The 7 Layers of OSI model 

<img width="409" height="254" alt="image" src="https://github.com/user-attachments/assets/0194bab5-1d45-4f19-9fe5-ffacf4e7712d" />

# Common Network Topologies

* Bus: All devices connect to a single central cable (the "bus"). Simple and cheap, but if the main cable fails, the whole network goes down. Also prone to collisions since everyone shares the same medium.
* Star: All devices connect to a central device (hub or switch). Most common topology today. If one cable/device fails, only that node is affected — not the whole network. The central device is a single point of failure though.
* Ring: Devices connect in a closed loop, each device connects to exactly two others. Data travels around the ring (often in one direction). A single break can disrupt the whole ring unless it's a dual-ring setup.
* Mesh: Every device connects to every other device (full mesh) or to several others (partial mesh). Highly redundant and fault-tolerant, but expensive and complex to wire.
* Hybrid: A combination of the above (e.g., star-of-rings), common in real-world enterprise networks.

# Format of MAC Addresses

* A MAC (Media Access Control) address is a 48-bit (6-byte) identifier, usually written as 12 hexadecimal digits grouped in pairs separated by colons or hyphens:

00:1A:2B:3C:4D:5E

Structure:

* First 24 bits (3 bytes) = OUI (Organizationally Unique Identifier) — assigned by IEEE to the manufacturer (e.g., Dell, Intel, Apple).
* Last 24 bits (3 bytes) = Device-specific serial number assigned by the manufacturer.

* MAC addresses are burned into the network interface card (NIC) at manufacture, so they're often called "physical" or "hardware" addresses — though they can be spoofed/changed in software.

# Role of MAC Addresses

* MAC addresses operate at Layer 2 (Data Link). Their job is to identify a specific network interface on a local network segment — they get devices talking to each other on the same LAN.

Key points:

* Used inside Ethernet frames as the source and destination address.
* Only relevant for local delivery — they don't route across the internet. Once a packet leaves the local network (through a router), the * MAC address changes at each hop, while the IP address stays the same end-to-end.
* Every switch keeps a table (the MAC address table / CAM table) mapping MAC addresses to physical switch ports so it knows where to forward frames.


# Hubs and Switches

Both connect devices on a LAN, but very differently:

Hub (Layer 1 device):

* "Dumb" device — has no awareness of addresses.
* Any data received on one port is broadcast out to all other ports.
* Creates one single "collision domain" — all devices share bandwidth and can collide with each other's transmissions.
* Largely obsolete today.

Switch (Layer 2 device):

* "Smart" device — reads the destination MAC address in each frame.
* Learns which MAC addresses live on which port (builds a MAC address table) and forwards frames only to the correct port.
* Each port is its own collision domain, dramatically reducing collisions and improving efficiency.
* Still one broadcast domain (unless VLANs are configured), meaning broadcast traffic still reaches every port.

# What ARP Is For

* ARP = Address Resolution Protocol.

* Its purpose: to map an IP address (Layer 3) to a MAC address (Layer 2). Devices know who they want to talk to by IP address (e.g., 192.168.1.10), but to actually send an Ethernet frame on the local network, they need the destination's MAC address. ARP bridges that gap.

# How ARP Works

* Device A wants to send data to Device B on the same local network. It knows B's IP address but not its MAC address.
* Device A checks its ARP cache (a local table of recently resolved IP-to-MAC mappings). If it's there, done — skip to step 5.
* If not cached, Device A sends an ARP Request — a broadcast frame ("Who has IP 192.168.1.10? Tell 192.168.1.5") sent to the entire local network (destination MAC = FF:FF:FF:FF:FF:FF).
* Every device on the local network receives the broadcast, but only the device that owns that IP address responds with an ARP Reply, sent directly (unicast) back to Device A, containing its MAC address.
* Device A stores this mapping in its ARP cache and can now send the actual data frame directly to Device B's MAC address.

ARP caches have a timeout, so entries expire and need to be re-resolved periodically.

# The Role of the Default Router/Default Gateway

* The default gateway is the device (usually a router) that a host sends traffic to when the destination is not on the local network.

* Every device is configured with a default gateway IP address (part of its network settings, along with its own IP, subnet mask, etc.).
* When a device wants to communicate with an IP address outside its own subnet, it can't reach it directly — it forwards the packet to the default gateway, which then handles routing it toward the destination (potentially through many more routers).
* Without a default gateway configured, a device can only communicate with others on its own local subnet.

# ARP and the Default Gateway

* ARP is only used for local communication, even when the ultimate destination is remote.

* When Device A wants to send data to a remote IP (say, a website's server on the internet):

* Device A checks: is the destination IP on my local subnet? (It compares against its own IP + subnet mask.)
* Since it's not local, Device A doesn't ARP for the destination's IP directly — instead, it ARPs for the default gateway's IP address (if not already cached).
* It gets back the gateway's MAC address.
* Device A sends the frame with the destination IP = the remote server, but destination MAC = the gateway's MAC address.
* The gateway receives the frame, strips the Ethernet header, looks at the IP layer, and routes the packet onward (possibly to another router, repeating a similar process at each hop), eventually delivering it to the destination on its own local network.

* MAC addresses only ever need to match the next hop, not the final destination — IP addresses stay consistent across the whole journey, MAC addresses change hop-by-hop.

# ARP and Broadcast Domains

* ARP requests are broadcasts, and broadcasts only travel within a broadcast domain — the set of devices that will receive a broadcast frame sent by any one of them.
* A broadcast domain is typically bounded by a router (or Layer 3 boundary) or by VLAN configuration on switches. Switches forward broadcasts to all ports (within the same VLAN); routers do not forward broadcasts between networks.
* This is exactly why ARP can only resolve addresses for devices on the same local network/broadcast domain — an ARP request sent by Device A will never reach a device on a different network across a router, because the router blocks the broadcast.
* This is precisely why the default gateway concept is necessary: to reach devices outside your broadcast domain, you must ARP for and go through the gateway, since you can never directly ARP for something outside your local broadcast domain.