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

![image](https://github.com/user-attachments/assets/3a1b5544-2d55-4819-8f75-95a7c5100de1)

* **NOTE: Once the drop-in file has been configured, recomment these lines!**
#### Custom rsyslog Drop-in file
* Use the ``cd /etc/rsyslog.d/`` command to navigate to the rsyslog directory
* Use the ``wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`` command to download the drop-in file located at that address off the internet
* Use the ``cat`` command to ensure the file was successfully downloaded:

![image](https://github.com/user-attachments/assets/d3e04fa7-aeca-4434-893f-5ec82a901e89)

* Finally, use the ``sudo systemctl restart rsyslog`` command to restart rsyslog to enact the changes.
* Afterwards you can use the ``tree command`` on the "remote-syslog" directory to see the different organized log folders:

![image](https://github.com/user-attachments/assets/7c232593-150c-4cff-95ad-bcba350a2a9a)


### Client
* Use the ``yum install syslog`` command to install syslog on the client device
* Use the ``vi /etc/rsyslog.d/name.conf`` command to create a new configuration file named "name.conf" 
* Enter the line ``user.notice @[server-address]`` and save the file
* * user= syslog facility
* * notice = syslog priority
* * @ = UDP, @@ = TCP
* * Remote Syslog Server Address

### Authpriv Logging & Forwarding
#### Client
* To send all Authpriv logs to the server, add the following line to the /etc/rsyslog.d/name.conf file and save the file:
* * ``authpriv.* @[server-address]``
* Then restart rsyslog using the ``sudo systemctl restart rsyslog`` command
#### Firewall
* To configure Authpriv Forwarding on the firewall, the following configuration must be made, committed, and saved:
* * ``set system syslog host [server-address] facility authpriv level info``