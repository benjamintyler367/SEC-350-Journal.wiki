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

Type nmtui into your terminal and configure your network as follows (with your own IP addresses), using this tool was an issue for some due to not knowing if it was installed on the machine, xubuntu installs it by default. 

![image](https://github.com/user-attachments/assets/5f1f6918-84c9-4c4c-82fe-c7e1a7d5f710)

Then go into the Activate a Connection section and deactviate and activate the connection. You now should be online. 

## Configuring basic routing on fw01

Configure your network adapters as follows

![image](https://github.com/user-attachments/assets/a62bbb50-1d4f-422f-8260-a63be8789564)

Enter the following to set your systems host name.

![image](https://github.com/user-attachments/assets/1215bb22-9b5d-469d-aa7d-5b30b2956463)

Do the following commands while in config mode in VYOS to set names for your network adapters.

![image](https://github.com/user-attachments/assets/eeb47d15-401a-42a2-98af-8a14c60cff3e)

Set the interfaces to the following addresses using the command `set interfaces ethernet ethX address IPADDRESS/MASK` in configure mode followed by `commit` , `save` and then `exit` .

Heres my completed confgiuration: 

![image](https://github.com/user-attachments/assets/57ef64b1-e358-4454-9cca-d1961932ecf9)

We now need to set the default gateway and the DNS server so that the firewall can connect out to the internet. Default gateway is 10.0.17.2. 

Enter the following commands:

`configure`

`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`

`set system name-server 10.0.17.2`

`commit`

`save`

Then do `ping -c1 google.com` to test the connection configuration you just made. This (below) is exactly what were looking for. 

![image](https://github.com/user-attachments/assets/3fee7912-669b-44a6-bea1-f4e841ccc269)


## Configuring web01

Make a new root user and change the hostname upon logon:

`adduser benjamin`

`passwd benjamin` 

`usermod -aG wheel benjamin` 

`hostnamectl set-hostname web01-benjamin`

Set the following in nmtui

![image](https://github.com/user-attachments/assets/b315abac-779d-4d40-82aa-dae1f06c34e8)

Now we need to configure NAT on your firewall. Do the following commands on the firewall to set it up:

`configure`

`set nat source rule 10 description "NAT FROM DMZ to WAN"`

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address 172.16.50.0/29`

`set nat source rule 10 translation address masquerade`

`commit`

`save`

After this go back onto web01 and ping 8.8.8.8 and if it works you did it right. 

![image](https://github.com/user-attachments/assets/5bbcda36-e7ac-41de-84dd-df88a2d3ada3)

## Configuring fw01 for DNS forwarding

Enter the following: 

![image](https://github.com/user-attachments/assets/56b54963-5bc9-4bab-9d03-bc7f0e0a3ea8)

Now from web01 you should be able to ping google.com

![image](https://github.com/user-attachments/assets/ae8035af-f0a8-4739-b06e-7c9c566387a6)

## Configure log01









