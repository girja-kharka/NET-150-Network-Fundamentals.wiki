# Subnetting 

**Segments in a network for better performance, security, and easy troubleshooting.**

# Network Addressing: IP Address

**IP Address includes both the Network ID (zip code) and Host ID**

**Net ID is always at the beginning of the address**

# Network Addressing: IP Address (3)

• Example:

**Binary IP Address:**

10000001101010100001001011011100

**Translated to dotted decimal:**

129.170.18.220

**Subnet mask** is /24

Means first 24 bits are Network ID

So,

**Network ID** is 129.170.18

**Host ID** is 220

<img width="1000" height="573" alt="{33FE94F2-50E4-4996-9A34-B5CA65A2730E}" src="https://github.com/user-attachments/assets/b49184bf-b842-4e11-91c0-8293ccb77fab" />

## IP Address Classes

**• Initially, IP addresses were split up into ranges called “classes”.**

• Class A = 1.0.0.0 – 127.255.255.255 (SNM = /8)

**o Typically for ISPs and large corporations**

• Class B = 128.0.0.0 – 191.255.255.255 (SNM = /16

**o Typically for universities and medium-sized businesses**

• Class C = 192.0.0.0 – 223.255.255.255 (SNM = /24)

**o Typically for small businesses and home networks**

• Class D and E do exist but are not applicable here.

**o Multicasting (i.e. streaming and stock market data) and research**

### Lab 4-2 Subnetting 

**PC Configurations** : Entered the calculated IP address, subnet mask, and the default gateway on each PC. 

**How PDUs worked** : used the PDU tool to send ICMP based test similar to a network ping as a result we could see if it was successful or it failed. 

**Subnetting and Host address Calculations** : started from each subnet (192.168.1.0/27) then within each subnet's block I found the first usable IP address, gateway and the broadcast IP. 


**LAB LINK Document Link**

https://docs.google.com/document/d/1fNrmb40wUs0sAFr3Pa444Exc8558j8x61o_3yteM-HY/edit?tab=t.0



 