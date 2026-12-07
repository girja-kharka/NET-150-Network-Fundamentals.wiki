# 1. OSI Model, Network Devices & Addresses

## OSI Model

- Layer 1 – Physical: Transmits bits through cables, signals, and physical connections.
- Layer 2 – Data Link: Uses MAC addresses and Ethernet frames to communicate within a LAN.
- Layer 3 – Network: Uses IP addresses and routing to communicate between networks.
- Layer 4 – Transport: Handles end-to-end communication using TCP and UDP.
- Layer 5 – Session: Establishes, manages, and terminates communication sessions.
- Layer 6 – Presentation: Handles encryption, compression, and data formatting.
- Layer 7 – Application: Provides network services to applications.

### Data Units
- Layers 5–7: Data
- Layer 4: Segments (TCP) / Datagrams (UDP)
- Layer 3: Packets
- Layer 2: Frames
- Layer 1: Bits

## Network Devices

### Hub
- Operates at Layer 1.
- Connects multiple devices.
- Broadcasts incoming signals to all ports.
- Does not identify MAC addresses.
- Creates one shared collision domain.

### Switch
- Operates at Layer 2.
- Connects devices within a LAN.
- Uses MAC addresses to forward frames.
- Learns and stores MAC addresses in a MAC address table.
- Each port is a separate collision domain.
- Supports VLANs.

### Multilayer Switch
- Operates at Layers 2 and 3.
- Performs switching and routing.
- Can route traffic between VLANs.
- Uses MAC and IP addresses.

### Router
- Operates at Layer 3.
- Connects different networks.
- Uses IP addresses to forward packets.
- Maintains a routing table.
- Determines the best path to a destination.
- Requires IP addresses, subnet masks, and routing configuration.

## MAC Addresses

- MAC stands for Media Access Control.
- Operates at Layer 2.
- Contains 48 bits (6 bytes).
- Written using hexadecimal characters.
- Identifies a network interface.
- Usually assigned by the manufacturer.

### MAC Address Structure
- OUI: First 24 bits (6 hexadecimal digits).
- UID: Last 24 bits (6 hexadecimal digits).
- OUI identifies the organization assigned the address block.
- UID identifies the interface within that allocation.
- MAC addresses can be unicast, multicast, or broadcast.

## IPv4 Addresses

- IPv4 operates at Layer 3.
- Contains 32 bits.
- Written using four decimal octets.
- Each octet ranges from 0–255.
- Identifies a device on an IP network.

### Network ID and Host ID
- Network ID identifies the network.
- Host ID identifies a device within the network.
- The subnet mask determines which bits belong to the network and host portions.
- The network address identifies the subnet.
- The broadcast address sends traffic to all hosts on a subnet.

### Private IPv4 Ranges
- Class A: 10.0.0.0/8
- Class B: 172.16.0.0/12
- Class C: 192.168.0.0/16

### Reserved IPv4 Addresses
- 127.0.0.1: Loopback address.
- 169.254.0.0/16: APIPA address range.
- 0.0.0.0: Unspecified address.
- 255.255.255.255: Limited broadcast address.
- 224.0.0.0/4: Multicast range.
- Public IP addresses are globally routable.
- Private IP addresses are used inside local networks.

# 2. Subnetting, VLSM & Network Routing

## Subnet Masks

- A subnet mask separates the network portion from the host portion of an IP address.
- CIDR notation represents the number of network bits.
- More network bits mean fewer available host addresses.
- Fewer network bits mean more available host addresses.
- Usable hosts are calculated using 2^h - 2 for traditional IPv4 subnets.
- H represents the number of host bits.

## VLSM

- VLSM stands for Variable Length Subnet Masking.
- Allows different subnet sizes within one network.
- Reduces wasted IP addresses.
- Assigns subnet sizes based on the number of required hosts.
- Always allocate the largest subnet first.
- Calculate network address, usable host range, and broadcast address.
- Avoid overlapping subnet ranges.

## Important Subnet Sizes

- /24: 254 usable hosts.
- /25: 126 usable hosts.
- /26: 62 usable hosts.
- /27: 30 usable hosts.
- /28: 14 usable hosts.
- /29: 6 usable hosts.
- /30: 2 usable hosts.
- /31: Used for point-to-point links.
- /32: Represents one individual IP address.

## Wildcard Masks

- A wildcard mask is the inverse of a subnet mask.
- Commonly used in routing protocols and access control lists.
- A zero means the corresponding bit must match.
- A one means the corresponding bit is ignored.
- Calculate it by subtracting each subnet mask octet from 255.

## Network Topologies

- Bus: All devices share one main communication cable.
- Star: All devices connect to a central switch or hub.
- Ring: Devices connect in a circular arrangement.
- Mesh: Devices have multiple connections for redundancy.
- Tree: Uses a hierarchical structure of connected networks.
- Hybrid: Combines multiple topology types.

## MAC Address Tables

- Store MAC addresses learned by a switch.
- Associate MAC addresses with switch ports and VLANs.
- Help switches forward frames to the correct destination.
- Unknown destination MAC addresses are flooded within the VLAN.
- Switches learn MAC addresses by examining incoming frame source addresses.

### Useful Commands
- `show mac address-table`
- `show mac address-table dynamic`

## Routing Tables

- Store information about reachable networks.
- Identify destination networks and next hops.
- Help routers determine where to forward packets.
- Can contain connected, static, and dynamically learned routes.
- The most specific matching route is generally preferred.

### Useful Commands
- `show ip route`
- `show ip route connected`
- `show ip route static`

## Default Gateway

- A default gateway is usually a router interface.
- Allows devices to communicate with other networks.
- Devices use it when the destination is outside their local subnet.
- Must be configured correctly for external network communication.

## Static vs. Dynamic Routing

### Static Routing
- Routes are manually configured.
- Does not automatically adapt to network changes.
- Simple and predictable.
- Best suited for smaller or stable networks.

### Dynamic Routing
- Uses routing protocols to learn routes automatically.
- Updates routing information when network conditions change.
- Suitable for larger networks.
- Requires additional processing and configuration.

## Routing Protocols

### RIPv2
- Dynamic distance-vector routing protocol.
- Uses hop count as its metric.
- Maximum of 15 usable hops.
- A hop count of 16 means unreachable.
- Supports VLSM and CIDR.
- Uses UDP port 520.

### OSPF
- Open Shortest Path First.
- Dynamic link-state routing protocol.
- Uses cost as its metric.
- Uses the Dijkstra shortest-path algorithm.
- Supports VLSM and CIDR.
- Area 0 is the backbone area.
- Uses IP protocol number 89.

### IGP vs. EGP
- IGP: Routes traffic within an autonomous system.
- Examples of IGP: RIP, OSPF, EIGRP.
- EGP: Exchanges routing information between autonomous systems.
- BGP is the main exterior routing protocol used on the internet.

# 3. Wireless Networking, VLANs & Protocols

## Wireless Networking

### SSID
- Stands for Service Set Identifier.
- The name of a wireless network.
- Allows users to identify and connect to a Wi-Fi network.

### Access Point
- Provides wireless connectivity.
- Allows wireless devices to connect to a wired network.
- Connects wireless clients to the LAN.

### Wireless Channels
- Divide wireless frequency bands into communication channels.
- Help organize wireless communication.
- Overlapping channels can cause interference.
- Common 2.4 GHz non-overlapping channels are 1, 6, and 11.

### WPA2
- Stands for Wi-Fi Protected Access 2.
- Provides wireless network security.
- Uses encryption to protect wireless communication.
- Commonly uses AES-CCMP.
- Requires a strong password for personal networks.

### Wireless Router
- Combines router, switch, and wireless access point functions.
- Often provides DHCP and NAT.
- Connects wireless and wired devices.
- Can provide internet access to a local network.

## DHCP

- Stands for Dynamic Host Configuration Protocol.
- Automatically assigns IP configuration to devices.
- Provides IP addresses, subnet masks, default gateways, and DNS servers.
- Uses UDP ports 67 and 68.

### DHCP DORA Process
- Discover: Client searches for a DHCP server.
- Offer: Server offers an IP address.
- Request: Client requests the offered address.
- Acknowledge: Server confirms the assignment.

## VLANs

- VLAN stands for Virtual Local Area Network.
- Divides a physical network into separate logical networks.
- Separates broadcast domains.
- Improves network organization and security.
- Allows devices to be grouped by department or purpose.
- Communication between different VLANs requires Layer 3 routing.

### Access Ports
- Carry traffic for one VLAN.
- Usually connect to PCs, printers, and other end devices.
- Frames are normally untagged.

### Trunk Ports
- Carry traffic for multiple VLANs.
- Commonly connect switches and routers.
- Use IEEE 802.1Q tagging to identify VLAN traffic.

### Inter-VLAN Routing
- Allows devices in different VLANs to communicate.
- Can be configured using router-on-a-stick.
- Can also be configured using a multilayer switch and SVIs.

## Networking Protocols

### ICMP
- Internet Control Message Protocol.
- Used for diagnostics and error reporting.
- Used by ping.
- Does not use TCP or UDP ports.

### ARP
- Address Resolution Protocol.
- Resolves IPv4 addresses into MAC addresses.
- Used for local network communication.
- Uses broadcast requests to discover MAC addresses.
- Stores learned mappings in an ARP cache.

### DHCP
- Automatically assigns IP configuration.
- Uses UDP ports 67 and 68.
- Uses the DORA process.

### HTTP
- Hypertext Transfer Protocol.
- Transfers web pages and web resources.
- Operates at the Application Layer.
- Uses TCP port 80.

### HTTPS
- Secure version of HTTP.
- Uses TLS encryption.
- Commonly uses TCP port 443.

### DNS
- Domain Name System.
- Converts domain names into IP addresses.
- Uses UDP and TCP port 53.

### Protocol Quick Review
- ICMP: Network diagnostics.
- ARP: IPv4-to-MAC resolution.
- DHCP: Automatic IP configuration.
- HTTP: Web communication.
- HTTPS: Secure web communication.
- DNS: Name resolution.
- RIPv2: Dynamic routing.
- OSPF: Link-state routing.

# 4. Networking Commands, Security & Troubleshooting

## Windows Networking Commands

### ipconfig
- Displays basic IP configuration.
- Shows IPv4 address, subnet mask, and default gateway.
- Helps identify network configuration problems.

### ipconfig /all
- Displays detailed network configuration.
- Shows MAC address (Physical Address).
- Shows DHCP status.
- Shows DNS servers.
- Shows lease information.

### ping
- Tests connectivity between devices.
- Uses ICMP Echo Request and Echo Reply.
- Displays response time.
- Helps identify connectivity problems.
- Request timed out means no response arrived before the timeout.

### tracert
- Shows the network path to a destination.
- Displays routers (hops) along the path.
- Helps identify where communication may be failing.
- Uses TTL values to identify successive hops.

### nslookup
- Queries DNS servers.
- Resolves domain names into IP addresses.
- Can perform reverse DNS lookups.
- Helps troubleshoot DNS problems.

### Additional Commands
- `arp -a`: Displays the ARP cache.
- `ipconfig /release`: Releases a DHCP IPv4 address.
- `ipconfig /renew`: Requests a new DHCP IPv4 address.
- `ipconfig /flushdns`: Clears the DNS resolver cache.

## Network Security

### CIA Triad

**Confidentiality**
- Protects information from unauthorized access.
- Uses passwords, encryption, and access controls.

**Integrity**
- Ensures information remains accurate and unchanged without authorization.
- Uses hashing and digital signatures.

**Availability**
- Ensures systems and data remain accessible.
- Uses backups, redundancy, and disaster recovery.

### Firewall
- Monitors incoming and outgoing network traffic.
- Blocks unauthorized connections.
- Allows traffic based on security rules.
- Filters traffic using IP addresses, ports, and protocols.
- Can be hardware-based or software-based.

### IDS (Intrusion Detection System)
- Monitors network traffic.
- Detects suspicious activities.
- Generates alerts about potential attacks.
- Usually does not automatically block traffic.

### IPS (Intrusion Prevention System)
- Monitors network traffic.
- Detects suspicious activities.
- Can automatically block malicious traffic.
- Helps prevent network attacks.

### IDS vs. IPS
- IDS: Detects and alerts.
- IPS: Detects and prevents.

## Troubleshooting Methodology

### Step 1: Identify the Problem
- Gather information.
- Identify affected devices.
- Determine what is not working.

### Step 2: Establish a Theory
- Consider possible causes.
- Check cables, IP addresses, and configurations.

### Step 3: Test the Theory
- Run diagnostic commands.
- Test connectivity.
- Verify the suspected cause.

### Step 4: Plan and Implement a Solution
- Choose an appropriate fix.
- Apply changes carefully.

### Step 5: Verify Functionality
- Retest the network.
- Confirm that the issue is resolved.

### Step 6: Document Results
- Record the problem.
- Record the cause.
- Record the solution.

## Bottom-Up Troubleshooting

- Layer 1: Check cables, power, and physical connections.
- Layer 2: Check switches, MAC tables, and VLANs.
- Layer 3: Check IP addresses, subnet masks, gateways, and routing.
- Layer 4: Check TCP/UDP communication and ports.
- Layers 5–7: Check sessions, encryption, DNS, applications, and services.

## Common Network Problems

- 169.254.x.x address: Usually indicates DHCP configuration or connectivity problems.
- No internet: Check IP address, default gateway, router, and DNS.
- VLAN communication failure: Check VLAN assignments, trunk ports, and routing.
- DNS failure: Check DNS server settings and use nslookup.
- Cannot reach another network: Check subnet masks, default gateway, and routing tables.

# 5. Cisco Packet Tracer & Network Configuration

## Packet Tracer

- Cisco Packet Tracer is a network simulation tool.
- Allows users to build and configure virtual networks.
- Used to practice routing, switching, VLANs, and wireless networking.
- Supports testing and troubleshooting.
- Simulation mode allows users to inspect packet movement.

## Connecting Network Devices

### PCs to Switches
- Use a Copper Straight-Through cable.
- Connect the PC Ethernet interface to a switch port.
- Verify that the connection becomes active.

### Switches to Routers
- Connect a switch port to a router Ethernet interface.
- Use an appropriate Ethernet cable.
- Configure the router interface with an IP address and subnet mask.
- Enable the interface.

### Routers to Routers
- Connect router interfaces using Ethernet or serial connections.
- Assign IP addresses in the same subnet on each side of the link.
- Enable the interfaces.
- Configure routing so the routers can reach other networks.
- Configure clock rate on the DCE side of a serial connection when required.

## Router Configuration

### Important Cisco Commands
- `enable`: Enters privileged EXEC mode.
- `configure terminal`: Enters global configuration mode.
- `interface`: Selects a router interface.
- `ip address`: Assigns an IP address and subnet mask.
- `no shutdown`: Enables an interface.
- `exit`: Leaves the current configuration mode.
- `show ip interface brief`: Displays interface IP addresses and status.
- `show running-config`: Displays the current configuration.

## PC Configuration

- Open the PC.
- Select Desktop.
- Open IP Configuration.
- Select Static or DHCP.
- Configure the IP address.
- Configure the subnet mask.
- Configure the default gateway.
- Configure DNS if needed.
- Test connectivity using ping.

## PDU vs. Ping

### PDU
- Stands for Protocol Data Unit.
- Packet Tracer uses PDUs to simulate network communication.
- Allows users to inspect packet movement.
- Helps understand how protocols work.
- Useful for studying the OSI model.

### Ping
- Tests connectivity between devices.
- Uses ICMP.
- Shows whether a destination responds.
- Helps verify network configuration.

## VLAN Configuration

### Creating a VLAN
- Enter privileged EXEC mode.
- Enter global configuration mode.
- Create the VLAN.
- Assign a VLAN name.

### Configuring an Access Port
- Select the switch interface.
- Set the port to access mode.
- Assign the VLAN number.
- Connect the end device.

### Configuring a Trunk Port
- Select the switch interface.
- Set the port to trunk mode.
- Allow the required VLANs if necessary.
- Use trunk links to carry multiple VLANs.

### Verification Commands
- `show vlan brief`: Displays VLANs and assigned ports.
- `show interfaces trunk`: Displays trunk ports.
- `show mac address-table`: Displays learned MAC addresses.

## Wireless Router Configuration

- Add a wireless router.
- Configure its SSID.
- Select WPA2 security.
- Set a strong wireless password.
- Configure its LAN IP address.
- Enable DHCP if automatic addressing is needed.
- Open the laptop wireless settings.
- Search for the SSID.
- Connect using the wireless password.
- Verify IP configuration.
- Test connectivity.

## Important Verification Commands

- `show ip interface brief`: Checks router interface status.
- `show running-config`: Checks device configuration.
- `show ip route`: Checks routing information.
- `show vlan brief`: Checks VLAN assignments.
- `show interfaces trunk`: Checks trunk configuration.
- `show mac address-table`: Checks learned MAC addresses.
- `ping`: Tests connectivity between devices.

