# VYOS
## Introduction
* VyOS is an open source network operating system (NOS). It is installed on routers and can be used to configure routing protocols, firewalls, DHCP, NAT,etc.

## Default Credentials
* Username: vyos
* Password: vyos
## Command Line
* The command line structure is very similar to the CLI found in Cisco. 
### Configure, Commit, Save, Exit
* To make any changes to the system, the ``configure`` command must be used to enter the configure terminal.
* After the configuration has been made, the ``commit`` command must be used to make the change for the current running configuration
* To make the configuration change permanent and on boot, the ``save`` command must be used. 
* Finally, once all configurations are complete, use the ``exit`` command to leave the configure terminal.

## List of Commands
### Hostname
* ``set system host-name [name]`` - Changes the hostname of the device to [name]
### User Accounts
* ``set system login user [username]`` - creates a new user account with the name [username]
* ``set system login user [username] authentication plaintext-password [password]`` - changes the password for the user named [username] to [password]
* ``set system login user [username] disable`` - Locks the account named [username]
### Address & Interfaces
* ``show interfaces`` - Prints all the current interfaces on the device
* ``delete interfaces ethernet eth# address dhcp`` - Deletes DHCP on the given Ethernet Interface
* ``set interfaces ethernet [eth#] description [description]`` - Sets the description for the given Ethernet Interface
* ``set interfaces ethernet [eth#] address [IPADDRESS/MASK]`` - Sets the IP address and subnet mask for the given Ethernet Interface
### NAT

### DNS


# Sources
* https://vyos.io/
* https://en.wikipedia.org/wiki/VyOS
* https://support.vyos.io/support/solutions/articles/103000096301-set-change-the-password-of-a-user
* https://docs.vyos.io/en/latest/configuration/system/login.html