# Overview
* In this lab we networked a CentOS machine and added it to our domain. We learned how to remotely access the system and explored some Linux commands.
## Networking DHCP01
* type "nmtui" into console

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/7a2d97f7-0fd3-4b95-b425-a285c954c552)

* **NOTE:** Use Tab/Arrow Keys to move around and Enter to select
* select "edit a connection"
* select the ethernet

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/25aa7364-df4e-4517-bee1-74f0599e3f66)

* Configure network similar to above
* * Subnet Mask goes with address
* make sure automatically connect is enabled
* select ok
* in console type "systemctl restart network"
* then type exit and relogin
### Making an admin account
* type "useradd [name]"
* type "passwd [name]" and create a password
* type "usermod -aG wheel [name]" to make them an administrator
* type exit and login as new admin account
## Remote Access from WKS01
* Before you can remote access, you need to create DNS records for DHCP01 (Reference [[Lab 02 : DNS + ADDS Role]])
* open powershell and type "ssh [name]@dhcp01-[name]" and enter your DHCP account's password
## History
* To view your command line history type "history"
* * | head -n # shows the first # commands
* To clear your history type "history -c"
### Bash History
* type "ls -la ~" to see the hidden files in your home directory
* type "cat .bash_history" to view the history
# Notes
## Commands
* sudo - allows you to execute a command as another user; default option is the superuser / root
* cat - it reads (concatenates) a file and outputs its contents in a standard format
* ls - lists a directory's contents
* pwd - prints the name of the current/working directory
* mkdir - creates a new directory
* man - loads the manual / documentation for a given command