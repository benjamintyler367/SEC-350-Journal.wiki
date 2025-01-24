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

To configure log01-benjmain I used the `nmtui` command to get into network manager to configure the hostname and networking. You can change the hostname in `nmtui` by going into the `set hostname` menu, to activate a connection after editing it go into the `activate a connection` and deactivate and reactivate the connection. Below is my networking configuration. 

![image](https://github.com/user-attachments/assets/7704092a-b57e-47b7-9ec4-1cc4132b8cc3)

Test the connection by typing `ping -c1 google.com` if there is 0% packet loss you're all good!

make a new sudo user by doing the following commands: 

`adduser benjamin` Makes the account.

`passwd benjamin` Changes the password for the account. 

`usermod -aG wheel benjamin` Adds the account the sudoers file, giving it super user permissions. 

`su - benmjamin` This will test the permissions on the account you just made. 


## Configuring httpd on web01

Install httpd by running `sudo dnf install httpd` and replying with `y` when prompted to. 

Enable and start httpd by running `sudo systemctl enable httpd` and then `sudo systemctl start httpd`.

To test if its running run `sudo systemctl status httpd`. If it is running properly it should look like this: 

![image](https://github.com/user-attachments/assets/3b34a31c-1b46-426e-be3b-9f1ad6482b6f)

To be able to access the web interface on web01 that we just set up we will need to modify the firewall rules, we will be doing this by using `sudo firewall-cmd` commands. 

See if the firewall is running by running `sudo systemctl status firewalld` if you see green test in the output you should be all good.

`sudo firewall-cmd --list-all` to see all the active firewall rules. 

Enter the following commands to get the firewall configured properly: 

`sudo firewall-cmd --permanent --add-service=http`

`sudo firewall-cmd --permanent --add-service=http`

This command will reload the the firewall and apply any changes you made: `sudo firewall-cmd --reload` 

`sudo firewall-cmd --list-all` to see if the changes were applied. 

`sudo systemctl restart httpd` 

## Testing httpd on rw01

To be able to get to the page hosted on web01 form rw01 go into, edit connections > ipv4 > routes > add > enter in your information. Here is mine:

![image](https://github.com/user-attachments/assets/155f1e74-8e6c-44f0-ab71-81917295248f)

The first address is the address of web01 and the last one is the WAN port on fw01. 

Now test it by going to the address of your web01 machine in the browser.


## Configuring rsyslog services on log01

Configure the firewall to allow UDP and TCP traffic through port 514:

`sudo firewall-cmd --permanent --add-port=514/tcp`

`sudo firewall-cmd --permanent --add-port=514/udp`

`sudo firewall-cmd --reload`

Check if rsyslog is installed by running `systemctl status rsyslog` if there's green in the output youre all good. 

Modify the /etc/rsyslog.conf file to allow receiving messages over port 514/tcp/udp. Un-comment the following lines:

![image](https://github.com/user-attachments/assets/0658bc1d-6462-4b5b-a70a-23496abe7cc2)

Run `sudo systemctl restart rsyslog` and then `netstat -tupan : grep 514` and if you see 514 youre all good. 


## Configuring rsyslog client on web01

Install rsyslog on web01 by using the command `sudo dnf install rsyslog`.

Run the following commands to, enable, start and check if its running:

`sudo systemctl enable rsyslog`

`sudo systemctl start rsyslog`

`sudo systemctl status rsyslog` If theres green text youre all good. 

Create the following file /etc/rsyslog.d/sec350.conf and fill it out like this:

![image](https://github.com/user-attachments/assets/6100fa8b-27cf-4f3e-8fba-c55ca37a18ed)

Restart rsyslog `sudo systemctl restart rsyslog`


## Test rsyslog messages from web01 to log01

On log01 use `tail -f /var/log/messages`

On web01 do `logger -t test TESTFROMWEB01TOLOG01` and the message should show up in the /var/log/messages file. 


## rw01->SSH->web01->SSH->log01

SSH from rw01 into web01 and then from web01 into log01. 

If you don't know how to use ssh this lab is too hard for you so I shall not be explaining how to do this. 



