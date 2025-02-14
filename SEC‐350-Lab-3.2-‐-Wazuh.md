# Lab Overview


# Lab 
## Installation

1. run: `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`

2. take the provided username and password and log into the web environment and change the username and password. 

3. enable the services: 

![image](https://github.com/user-attachments/assets/62495818-682f-4df1-a6ad-c08769fc8fe8)

4. Navigate to groups and make a new group called linux

5. Navigate to the agents tab and deploy an agent with the following specs: 

* Redhat/CentoS
* CentOS 6 or higher (Note, it will work on rocky 8)
* x86_64
* 172.16.200.10
* Linux

6. Run the commands it gives you on web01

7. Check the total agents dashboard and see if its added and alive. Green is good, if thing are green you did it right. 