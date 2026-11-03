# VLAN (Virtual Local Area Network)

**VLANs define broadcast domains in a Layer 2 network.**

* A broadcast domain is the set of all devices that will receive broadcast frames originating from any device within the set.

* Broadcast domains are typically bounded by routers because routers do not forward broadcast frames.

<img width="526" height="474" alt="image" src="https://github.com/user-attachments/assets/c77976da-024f-4e2f-a5b7-40f63d3053c4" />

<img width="583" height="437" alt="image" src="https://github.com/user-attachments/assets/fbfdb9b0-52b1-4cd0-9241-3b6d4a6c3e31" />


***

### **Traffic cannot pass directly to another VLAN but in order to connect 2 different VLAN you must use a routers or a layer 3 switches.**

## VLANs and Switch Interfaces

* When using VLANs, switchports need to be configured/defined for the appropriate VLAN

* Two types of port configurations:

o Access: An access port is for end-devices. Can only be assigned a single VLAN

o Trunk: Trunk ports carry multiple VLANs and are used to connect switches. Allows for the VLANs to span across multiple switches.

* Trunk ports “tag” the packets with the VLAN id #

* The VLAN id #’s must be consistent across switches.



