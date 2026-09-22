## Routing Table 

**This keeps information about the network address, interface, and the distance between endpoints/devices.**

## Cisco IOS

**Cisco Internetworking Operating System**

## Cisco IOS Config File

**• CIOS configurations can be thought of as one big text file**

**• When you enter a configuration command, you are really just adding, removing, or editing a line in that file**

**• Essentially two versions of the file**

**o Startup-config:** This is the last version that was saved. If the router/switch was restarted, this is the config that would load

**o Running-config:** This is the version of the config currently running in memory. It has all of the config changes made at the command line since it was last saved.

• **To save running-config:**

o **Command is:** copy running-config startup-config (or abbreviated)

**o copy run start**

## CIOS Command Modes

**Command Modes: Different ”levels” of command and configuration options**

**• User EXEC Mode: Basic monitoring and status commands**

**• Prompt is: router>**

**o Privileged EXEC Mode: Administrative Access (think root)**

**o Prompt is: router>#**

**• Global Config Mode: Device-wide configuration settings**

**• Prompt is: router(config)#**

**o Interface Config Mode: Configure interface settings**

**o Prompt is: router(config-if)#**

## Cisco IOS: Helpful Tips…

**• Certain commands can only run in certain modes**

**o Can use “exit” to go “up” a mode**

**o E.g. from Config mode to Privileged Mode**

**• To view the configuration file**

**o ”show run” from Privileged mode**

**o or “do show run” in Config mode**

**• Deleting configuration items**

**o To delete a line from the configuration – use “no”**

**o For example**

**• “ip address 192.168.3.100 255.255.255.0” will assign an IP to an interface**

**• ”no ip address 192.168.3.100 255.255.255.0” will remove that IP from the interface**


# Lab 5-1 - Routing Lab

**How did you connect to a router?**

**I assigned IP address and subnet mask to the interfaces and connected the nodes with the copper straight through cable.**

**Useful Command :**

show ip route (Display routing table on a router)

netstat -r (on a PCs command terminal)

### LAB DOCUMENT

https://docs.google.com/document/d/1rqI5mpThB70vMBoMhhB4c7AxfEWOE1mPPJvD9sHxvbs/edit?tab=t.0


