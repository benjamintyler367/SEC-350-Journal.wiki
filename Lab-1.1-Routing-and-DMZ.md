# Intro
In this lab we will be configuring Rw01, FW01, Web01 and Log01. 

## Box Overviews and Objectives

**Rw01** 

Overview: Road Warrior, this computer is on a different network from your organization. Running xubuntu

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

**Web01** 

Overview: This is the CentOS web server in the DMZ 

Objective: 
* Add user, set password, add to sudo (wheel) group
* Set hostname 
* Set ip config (static) including Gateway and DNS 
* Set firewall rules
* Configure as a webserver
* Configure as rsyslog client

**Log01** 

Overview: This is the CentOS log server in the DMZ, for now

Objective: 
* Add user, set password, add to sudo (wheel) group
* Set hostname 
* Set ip config (static) including Gateway and DNS 
* Set firewall rules
* Configure as rsyslog client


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


## Configuring rw01
**Secured the champuser account**

![image](https://github.com/user-attachments/assets/32d85765-02de-4f36-b306-54a10805be78)

**Added a new user (Benjamin)**

![image](https://github.com/user-attachments/assets/ecd9da72-072e-41af-a490-7c26ebfaa9f3)

Note: Tried to do it without being in sudo but sudo was needed so I ran `sudo !!` which allows me to run the previous command in sudo. 

**Set your hostname**

Type `sudo hostnamectl set-hostname rw01-_your_name_here_`

**Set a static IP address**

Type nmtui into your terminal and configure your network as follows (with your own IP addresses) 

![image](https://github.com/user-attachments/assets/5f1f6918-84c9-4c4c-82fe-c7e1a7d5f710)

Then go into the Activate a Connection section and deactviate and activate the connection. You now should be online. 

## Configuring basic routing on fw01

Configure your network adapters as follows

![image](https://github.com/user-attachments/assets/a62bbb50-1d4f-422f-8260-a63be8789564)

START WITH THE STEP AFTER "CONFIGURING BASIC ROUTING ON FW01"


