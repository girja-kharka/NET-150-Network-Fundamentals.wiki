# 

<img width="1025" height="592" alt="{222594F9-799A-4A12-94EB-07EAE01A2524}" src="https://github.com/user-attachments/assets/c32d8394-1090-47b9-aae4-6c97c29d6345" />

<img width="872" height="490" alt="{14AFB70F-87C8-4D8F-8CFB-ABFE8AAD1B36}" src="https://github.com/user-attachments/assets/7473cb98-bbd3-48e8-a03d-e3bfa7a04da8" />


# VLSM Tables – Knowing the Increments

• As we see with /23, there are certain patterns that can help us

figure out network addresses:

• /23 – 3rd octet increment of 2 (always even)

• /22 – 3rd octet increment of 4 (always multiple of 4)

• /21 – 3rd octet increment of 8 (always multiple of 8)

<img width="781" height="462" alt="{C91CF2D0-D003-4E59-AEF7-36D85E52C586}" src="https://github.com/user-attachments/assets/d26993f4-ba95-4b07-b4be-c9aec04494a6" />

# Determining Host Ranges

• Valid ranges for Host IP’s on a subnet are determined by:

o Cannot be all 0’s in Host ID (refers to network itself)

o Cannot be all 1’s in Host ID (broadcast address

Example: 

<img width="572" height="483" alt="{2956789F-D915-4A77-B509-4D528FEBF831}" src="https://github.com/user-attachments/assets/36767b55-866b-4aaf-8df8-ce8787469969" />

# VLSM Tables – Knowing the Increments

• As we see with /23, there are certain patterns that can help us

figure out network addresses:

• /23 – 3rd octet increment of 2 (always even)

• /22 – 3rd octet increment of 4 (always multiple of 4)

• /21 – 3rd octet increment of 8 (always multiple of 8)

# Private IP’s and Modern Networks

• IPv4 “exhaustion”

o All IPv4 addresses have been assigned by IANA

o Most organizations have their own limited Public IP addresses, or get some from their ISP

o Organizations typically have more systems than public IP’s – So…

• Must use Private IP Ranges for internal systems

o 10.0.0.0/8

o 172.16.0.0/12

o 192.168.0.0/24

• Private IP ranges are not routable on the Internet

### **NAT (Network Address Translation) is used to “map” private to public IP’s in an efficient manner**  






