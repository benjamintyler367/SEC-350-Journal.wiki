# Intro
In this lab we will be configuring Rw01, FW01, Web01 and Log01. 

## Box Overviews and Objectives

**Rw01** 

Overview: Road Warrior, this computer is on a different network from your organization. 

Objective: 
* Add a sudo user
* Configure ip, mask gateway and more
* Configure the ip route to direct cerrtian traffic to the DMZ

**Fw01** 

Overview: This is my VYOS firewall/router that connects to my SEC-350 (ISP), DMZ and LAN networks. 

Objective: 
* Add adapters to the VM 
* Configure hostname 
* Configure ip address config fo the three added interfaces
* Set default routing rules 
* Set DNS forwarding and forwarding rules
* Set NAT rules


## Ip assignments

**rw01, traveler**

WAN/24: 10.0.17.66

**fw01, edge01**

WAN/24: 10.0.17.166
DMZ/29: 172.16.50.2
LAN/24: 172.16.150.2

**web01, nginx**

DMZ/29: 172.16.50.3

**log01**

DMZ/29: 172.16.50.5


