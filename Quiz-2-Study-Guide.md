<html>
<body>
<!--StartFragment--><h1><span>1. Routing Basics</span></h1><h2><span>What Is Routing?</span></h2><ul><li><p><span>Routing is the process of moving data between different networks.</span></p></li><li><p><span>Routers connect separate networks and determine the best path for data.</span></p></li><li><p><span>Routing is necessary when devices communicate across different IP networks.</span></p></li></ul><h2><span>Broadcast Domains</span></h2><ul><li><p><span>A broadcast domain is a network area where devices receive the same broadcast messages.</span></p></li><li><p><span>Routers separate broadcast domains.</span></p></li><li><p><span>Switches normally forward broadcasts within the same VLAN.</span></p></li><li><p><span>VLANs create separate broadcast domains.</span></p></li></ul><h2><span>Switching vs. Routing</span></h2>
Switching | Routing
-- | --
Works mainly at Layer 2 | Works at Layer 3
Uses MAC addresses | Uses IP addresses
Connects devices within a LAN | Connects different networks
Uses a MAC address table | Uses a routing table

<h2><span>Configuring Static Routes</span></h2><p><span>General steps:</span></p><ol start="1"><li><p><span>Identify the destination network.</span></p></li><li><p><span>Identify the subnet mask.</span></p></li><li><p><span>Identify the next-hop IP address or exit interface.</span></p></li><li><p><span>Configure the route on the router.</span></p></li><li><p><span>Verify connectivity and the routing table.</span></p></li></ol><h2><span>Benefits of Dynamic Routing</span></h2><ul><li><p><span>Automatically learns network routes.</span></p></li><li><p><span>Adjusts when network paths change.</span></p></li><li><p><span>Reduces manual configuration.</span></p></li><li><p><span>Helps manage large networks.</span></p></li><li><p><span>Can select the best available path.</span></p></li></ul><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h1><span>2. Routing Protocols</span></h1><h2><span>What Are Routing Protocols?</span></h2><ul><li><p><span>Routing protocols allow routers to exchange information about networks.</span></p></li><li><p><span>They help routers discover available paths.</span></p></li><li><p><span>They update routing information when network conditions change.</span></p></li></ul><p><span>Examples:</span></p><ul><li><p><span>RIP</span></p></li><li><p><span>OSPF</span></p></li><li><p><span>EIGRP</span></p></li><li><p><span>BGP</span></p></li></ul><h2><span>IGP vs. EGP</span></h2>
IGP | EGP
-- | --
Interior Gateway Protocol | Exterior Gateway Protocol
Used within one autonomous system | Used between autonomous systems
Routes traffic inside an organization | Routes traffic between organizations/networks
Examples: RIP, OSPF, EIGRP | Example: BGP

<!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><h1><span>3. VLANs</span></h1><h2><span>What Is a VLAN?</span></h2><ul><li><p><span>VLAN stands for Virtual Local Area Network.</span></p></li><li><p><span>A VLAN logically separates devices into different networks.</span></p></li><li><p><span>Devices can be on the same physical switch but belong to different VLANs.</span></p></li><li><p><span>Each VLAN creates its own broadcast domain.</span></p></li></ul><h2><span>VLAN Example</span></h2>
VLAN | Department
-- | --
VLAN 10 | Administration
VLAN 20 | Students
VLAN 30 | IT Department
VLAN 40 | Guest Network

<h2><span>Benefits of VLANs</span></h2><ul><li><p><strong><span>Security:</span></strong><span> Separates sensitive devices and users.</span></p></li><li><p><strong><span>Organization:</span></strong><span> Groups devices by department or purpose.</span></p></li><li><p><strong><span>Performance:</span></strong><span> Reduces unnecessary broadcast traffic.</span></p></li><li><p><strong><span>Flexibility:</span></strong><span> Devices can belong to the same logical network without being physically connected to the same switch.</span></p></li><li><p><strong><span>Management:</span></strong><span> Makes networks easier to organize and maintain.</span></p></li></ul><h2><span>VLANs and Layer 3</span></h2><ul><li><p><span>VLANs operate at Layer 2.</span></p></li><li><p><span>Each VLAN is a separate broadcast domain.</span></p></li><li><p><span>Devices in different VLANs cannot communicate directly through a Layer 2 switch.</span></p></li><li><p><span>Layer 3 routing is required for communication between VLANs.</span></p></li><li><p><span>This process is called inter-VLAN routing.</span></p></li></ul><h3><span>Inter-VLAN Routing Methods</span></h3><p><strong><span>1. Router-on-a-Stick</span></strong></p><ul><li><p><span>Uses one physical router interface.</span></p></li><li><p><span>The interface is divided into subinterfaces.</span></p></li><li><p><span>Each subinterface handles a different VLAN.</span></p></li><li><p><span>Uses a trunk connection between the switch and router.</span></p></li></ul><p><strong><span>2. Layer 3 Switch (SVI)</span></strong></p><ul><li><p><span>Uses Switch Virtual Interfaces (SVIs).</span></p></li><li><p><span>Each VLAN can have its own virtual Layer 3 interface.</span></p></li><li><p><span>The Layer 3 switch routes traffic between VLANs.</span></p></li></ul><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h1><span>4. VLAN Ports</span></h1><h2><span>Access Ports</span></h2><ul><li><p><span>An access port belongs to one VLAN.</span></p></li><li><p><span>Usually connects end devices such as computers, printers, and servers.</span></p></li><li><p><span>Sends and receives regular Ethernet frames without VLAN tags on the connected device link.</span></p></li></ul><h2><span>Trunk Ports</span></h2><ul><li><p><span>A trunk port carries traffic for multiple VLANs.</span></p></li><li><p><span>Commonly connects switches to other switches or to routers.</span></p></li><li><p><span>Uses VLAN tagging to identify which VLAN each frame belongs to.</span></p></li><li><p><span>IEEE 802.1Q is the standard commonly used for VLAN tagging.</span></p></li></ul><h2><span>Access Port vs. Trunk Port</span></h2>
Access Port | Trunk Port
-- | --
Carries traffic for one VLAN | Carries traffic for multiple VLANs
Usually connects end devices | Usually connects network devices
Frames are normally untagged | Frames are VLAN-tagged
Example: PC connection | Example: Switch-to-switch connection

<h2><span>Important VLAN Terms</span></h2><ul><li><p><strong><span>VLAN ID:</span></strong><span> A number that identifies a VLAN.</span></p></li><li><p><strong><span>Native VLAN:</span></strong><span> The VLAN whose traffic is sent untagged across an 802.1Q trunk.</span></p></li><li><p><strong><span>802.1Q:</span></strong><span> Standard used to tag Ethernet frames with VLAN information.</span></p></li><li><p><strong><span>SVI:</span></strong><span> A virtual Layer 3 interface associated with a VLAN.</span></p></li><li><p><strong><span>Inter-VLAN Routing:</span></strong><span> Routing traffic between different VLANs.</span></p></li><li><p><strong><span>Broadcast Domain:</span></strong><span> The group of devices that receive the same Layer 2 broadcast traffic.</span></p></li></ul><!--EndFragment-->
</body>
</html>


## IGP (Interior Gateway Protocol)

A routing protocol used to exchange routing information within one autonomous system (AS).

## EGP (Exterior Gateway Protocol)

A routing protocol used to exchange routing information between different autonomous systems (AS).

## Access Port

A switch port that carries traffic for only one VLAN, typically connecting to an end device.

## Trunk Port

A switch port that carries traffic for multiple VLANs, typically connecting switches or a switch to a router.


## Switching vs. Routing

- Switching: Connects devices within the same local network (LAN) using MAC addresses.

- Routing: Connects different networks using IP addresses.
