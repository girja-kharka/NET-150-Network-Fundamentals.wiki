# Network Addressing

3 components to a computers network address.

Network ID: First part of IP Address.

Host ID: Second part of IP Address.

MAC Address: Unique to every network adapter.

IP address include both Network ID and Host ID (Net ID in the beginning). 

**Start of the Network(IPv4)**
 
Ex. 129.170.0.0/16

Any IP address from 129.170.0.1 to 129.170.255.254

**Binary Value**

<img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/6e024a29-f049-406d-89ce-f485d429745b" />


***


**MAC Address** : 

MAC address is 6 bytes (48 bits) in length.

The address is displayed in 12 hexadecimal digits.

The first 3 bytes(24 bits) is assigned by the manufacture and the last 3 bytes (24 bits) is assigned by the unique serial numbers assigned by the manufacturer for that specific hardware unit (like a finger print). 

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/5aefef80-1b4e-431e-b80a-7f19cb0566bb" />


***

## LAB 

**Wireshark** : gained more understanding on the MAC source and destination address. 

**Useful Command and Instructions** : 

ip a(same as Ipconfig in windows)

icmp (Wireshark filter)

ip route show (record the IP address of the default gateway)

**Errors during the lab** : Confused over the source and destination MAC Address. But I got it figured out I think. 


**Lab Document**

https://docs.google.com/document/d/18RHRgRImmKwY0bp7aoONXzTeKe3amnPq9xWnd65ScNM/edit?tab=t.0 

**Reference**

https://thecustomizewindows.com/2024/05/mac-address-understanding-and-examples/

https://www.khanacademy.org/computing/computers-and-internet/xcae6f4a7ff015e7d:digital-information/xcae6f4a7ff015e7d:binary-numbers/v/the-binary-number-system
