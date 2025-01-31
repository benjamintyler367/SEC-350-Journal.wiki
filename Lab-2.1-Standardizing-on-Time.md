# Lab Overview

In this lab, you will be standardizing time settings across different servers (rw01, web01, and log01) to improve log timestamp precision and timezone visibility. You'll modify the rsyslog configuration files to enable high-precision timestamps and ensure that log entries include timezone and offset information. The lab culminates in creating a technical journal page documenting time settings and log enhancement techniques for Ubuntu and Rocky Linux operating systems.


## Configuring RW01 
1. Run `date` to see the time and date. If it is in this format (below) it needs to be fixed using the following: 

![image](https://github.com/user-attachments/assets/176807bb-7baa-417e-a864-56c383785a13)

2. Run `logger -t test whattimeisit` to generate logs on the local system with times attached to them. 

3. Run `sudo cat /var/log/syslog | grep whattimeisit` this will show you the logs you just generated. 

4. Go into /etc/rsyslog.conf and comment out `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

5. Run `logger -t test whattimeisit` to generate logs on the local system again with times attached to them to see if the format has changed. 

6. Run `sudo cat /var/log/syslog | grep whattimeisit` this will show you the logs you just generated, if the format is year-month-dayThour:minute:second (example below)  

![image](https://github.com/user-attachments/assets/688f3ecd-ce46-4ef5-af46-b4927cd86279)


## Applying Change to web01 and log01

**Initial note:** Commands are generally the same but with some small but key differences in file-paths and services. 

1. Run `logger -t test time1onweb01`

2. Run `sudo cat /var/log/messages | grep time1onweb01` this should show it in the incorrect format, I provided an example of the incorrect format above. 

3. Go into `/etc/rsyslog.conf` and change the following line:

![image](https://github.com/user-attachments/assets/5f31f9ea-5818-4b14-bd10-3acca2997f34)

4. Run `sudo systemctl restart rsyslog` to restart the service and apply the changes.

5. Run `logger -t test time2onweb01` 

6. Run `sudo cat /var/log/messages | grep time2onweb01` to see if the time format changed, correct new time format below:

![image](https://github.com/user-attachments/assets/34833cf7-a936-449a-b3b0-5f1e5724d54a)

7. To do the same on log01 replace every command with "web01" in it with "log01"




