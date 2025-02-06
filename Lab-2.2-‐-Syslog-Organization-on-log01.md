# Lab Overview

In this lab, you will be implementing and organizing a comprehensive logging infrastructure across multiple systems (mgmt01, log01, web01, and fw01). The key objectives include:
1. Setting up mgmt01 as a management system with Chrome Remote Desktop for simplified remote access
2. Configuring log01 to receive and organize remote syslog messages using a custom rsyslog configuration that dynamically creates log files based on hostname, date, and process name
3. Modifying logging configurations on web01 and fw01 to forward authentication events to the centralized log01 server
4. Implementing secure authentication practices, such as exploring SSH key-based authentication and changing default passwords
5. Creating comprehensive documentation in your tech journal about logging configurations, authentication methods, and system management techniques
The overall goal is to enhance system monitoring, improve log organization, and develop a robust approach to capturing and managing security-related events across different network devices.


## Configuring mgmt01-benjamin

1. Go into nmtui and change the hostname to mgmt01-benjamin and configure the networking to the following:

![image](https://github.com/user-attachments/assets/325cf8c1-55ec-499e-aa64-635de209a00f)

2. Make sure to create a NAT source rule for the DMZ in the firewall, Mike Ng helped me with this by providing the documentation on how to do this. I will provide the link to his documentation: https://github.com/ItsMmmike/SEC-350/wiki/FW01---Vyos-Configuration 

3. Setup chrome remote desktop on the device. 


# II. log01: Log Organization

We will now be re configuring log01 so that logs shall be more effectively stored. In /etc/rsyslog.conf comment out the following lines: 

![image](https://github.com/user-attachments/assets/665ef171-92fa-4515-b100-ae8cbbe40272)

My lines looked a little different. 

Now we will be getting the new config and putting it into our /etc/rsyslog.d directory 

1. `cd /etc/rsyslog.d`

2. `sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`

3. Now cat the file to make sure its correct `cat 03-sec350.conf`

4. `systemctl restart rsyslog`

5. `ls -lR --color /var/log/remote-syslog/`

6. `cat /var/log/remote-syslog/web01-benjamin/2025.02.6.SEC350.log`

7. `logger -t SEC350 Testing web01->log01 custom rsyslog configuration` 





