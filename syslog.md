# syslog
## Introduction
* syslog is the standard logging system for unix-like systems. 
## Configuration
### Server
#### Firewall
* Configure the local Firewall to allow for syslog traffic
* * ``firewall-cmd --permanent --add-port=514/tcp`` and ``firewall-cmd --permanent --add-port=514/udp`` - Allows the ports used for syslog traffic
#### Initial Connection
* Use ``vi /etc/rsyslog.conf`` to enable TCP & UDP syslog reception:

![image](https://github.com/user-attachments/assets/f7b8f9b9-9ce5-4a83-954b-33d8895d937e)

* Use the ``systemctl restart syslog`` command to restart the service
* Use the ``netstat -tupan | grep 514`` command to make sure that the ports are properly listening: 
* **NOTE: Once the drop-in file has been configured, recomment these lines! **
#### Custom rsyslog Drop-in file
 


![image](https://github.com/user-attachments/assets/3a1b5544-2d55-4819-8f75-95a7c5100de1)
### Client
* Use the ``yum install syslog`` command to install syslog on the client device
* Use the ``vi /etc/rsyslog.d/name.conf`` command to create a new configuration file named "name.conf" 
* Enter the line ``user.notice @[server-address]`` and save the file
* * user= syslog facility
* * notice = syslog priority
* * @ = UDP, @@ = TCP
* * Remote Syslog Server Address