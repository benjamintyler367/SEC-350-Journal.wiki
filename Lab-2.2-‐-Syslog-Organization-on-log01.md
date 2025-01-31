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



