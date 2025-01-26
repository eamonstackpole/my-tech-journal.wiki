# syslog
## Introduction

## Configuration
### Server

### Client
* Use the ``yum install syslog`` command to install syslog on the client device
* Use the ``vi /etc/rsyslog.d/name.conf`` command to create a new configuration file named "name.conf" 
* Enter the line ``user.notice @[server-address]`` and save the file
* * user= syslog facility
* * notice = syslog priority
* * @ = UDP, @@ = TCP
* * Remote Syslog Server Address