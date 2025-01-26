# Routing and DMZ
# Configuration
## Rw01 (xubuntu)
### Networking
* Set Network Adapter to SEC350-WAN
* Use ``nmtui`` Network Manager to give the following network configurations

![image](https://github.com/user-attachments/assets/98dac5fc-315c-41bb-bd5f-c12792396359)
* (This makes the firewall WAN interface (10.0.17.2) the default gateway and DNS for Rw01)

### User Accounts
* Change the default passwords of the default accounts using the ``passwd`` command
* Use the ``adduser`` to create a new user account
* * use the ``usermod -aG sudo eamon`` command to give the user account sudo permissions
### Hostname
* Use the ``hostnamectl set-hostname Rw01-eamon`` to change the hostname to "Rw01-eamon"
## Fw01
### Networking
* Configure to have three Network Adapters
* * Network Adapter 1: WAN
* * Network Adapter 2: DMZ
* * Network Adapter 3: LAN
### Configuration

## Web01

## Log01





# Sources
https://support.vyos.io/support/solutions/articles/103000096301-set-change-the-password-of-a-user