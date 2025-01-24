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


## Configuring fw01 for DNS forwarding

Enter the following: 

![image](https://github.com/user-attachments/assets/56b54963-5bc9-4bab-9d03-bc7f0e0a3ea8)

Now from web01 you should be able to ping google.com

![image](https://github.com/user-attachments/assets/ae8035af-f0a8-4739-b06e-7c9c566387a6)
