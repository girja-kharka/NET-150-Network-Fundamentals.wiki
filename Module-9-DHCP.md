# DHCP (Dynamic Host Configuration Protocol)

Automatically assigns IP address to the host computers that are connect to the network.  

**DHCP server** – runs a service to assign and track IP addresses

## DORA – The IP Config Importer

DHCP Initialization Operations fall into four phases:

o Discover: Client attempts to discover a DHCP server

o Offer: IP lease offer from server to client

o Request: Client requests to use the IP lease sent by the server

o Acknowledgement: Server sends acknowledgement to client that the lease was accepted

**Why is it four step process and not 2 : its because multiple DHCP servers for redundancy – a client could get multiple offers** 

**With just DO, an attacker could spoof lot’s of DHCP requests**

o Without a confirmation process, the server would assign all the available IP’s

o That means legitimate clients can’t get IP’s – aka Denial-of- Service!

## DHCP Leases

DHCP assignments are only valid for certain period of time – called the “lease time”

Clients must “renew” their IP address with the DHCP server if they want to keep using it

Prevents systems from tying up addresses if they are no longer on the network

**To get a new IP address it can be done through renew and request to the DHCP server.**





