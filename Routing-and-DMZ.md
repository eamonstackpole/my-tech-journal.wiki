# Routing and DMZ
# Configuration
## Rw01 (xubuntu)
### Networking
* Set Network Adapter to SEC350-WAN
### User Accounts
* Change the default passwords of the default accounts using the ``passwd`` command
* Use the ``adduser`` to create a new user account
* * use the ``usermod -aG sudo eamon`` command to give the user account sudo permissions
### Hostname
* Use the ``hostnamectl set-hostname Rw01-eamon`` to change the hostname to "Rw01-eamon"
## Fw01

## Web01

## Log01





# Sources
https://support.vyos.io/support/solutions/articles/103000096301-set-change-the-password-of-a-user