## What I did in this LAB

### In this lab I setup a LAN network which consisted of the following:

* **Configuring a DHCP Pool on a Cisco Router through router command CLI with the following commands:**

enable

configure terminal

ip dhcp excluded-address 192.168.10.1 192.168.10.10

ip dhcp pool MYNETWORK(Anyname)

network 192.168.10.0 255.255.255.0

default-router 192.168.10.1

* **Setting up a sniffer in packet tracer and the steps are:**

Add a Sniffer from End Devices.

Connect Port 0 to the switch and Port 1 to the router.

Use copper straight through between the sniffer and the router/switch but between the sniffer use copper cross over.

Open the GUI tab and turn Service On.

Generate network traffic (ping, DHCP, HTTP).

View captured packets to examine network traffic.

* **Legitimate reasons a company may set up a sniffer on their organization:**

Troubleshooting: Find connection problems, packet loss, and network errors.

Security: Detect suspicious traffic, malware, and unauthorized access.

Performance: Identify slow connections and high bandwidth usage.

