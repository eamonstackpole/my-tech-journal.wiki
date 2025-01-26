# Routing and DMZ
# Configuration
## Rw01 (xubuntu)
### Networking
* Set Network Adapter to SEC350-WAN
* Use ``nmtui`` Network Manager to give the following network configurations

![image](https://github.com/user-attachments/assets/98dac5fc-315c-41bb-bd5f-c12792396359)
* (This makes the firewall (10.0.17.2) the default gateway and DNS for Rw01)

* To Allow the device to connect to Web01, a static route must be added:
* * Go to the Network Tab and select "Edit Connections"
* * Select the Interface and click on the settings button on the bottom left
* * Go to "IPv4 Settings" and select "Routes"
* * Configure similar to below:

![image](https://github.com/user-attachments/assets/1c2cc56a-03db-4805-9df0-0a711a741a93)

* (This has any address from the DMZ route via the Firewall's WAN interface)

### User Accounts
* Change the default passwords of the default accounts using the ``passwd`` command
* Use the ``adduser eamon`` to create a new user account named "eamon"
* * use the ``usermod -aG sudo eamon`` command to give the user account sudo permissions
### Hostname
* Use the ``hostnamectl set-hostname Rw01-eamon`` to change the hostname to "Rw01-eamon"
## Fw01 (VYOS)
### Networking
* Configure to have three Network Adapters
* * Network Adapter 1: SEC350-WAN
* * Network Adapter 2: SEC-350-DMZ-eamon.stackpole
* * Network Adapter 3: SEC-350-LAN-eamon.stackpole
### Configuration
* **Note:** all the following configurations  need to be commited & saved. Check [[vyos]] for more information.
#### Hostname
* Use the ``set system host-name fw1-eamon`` configuration to set the hostname to "fw1-eamon"
#### Interface Configuration
* Use the ``show interfaces`` command and note each of the interface names, matching them to Network Adapters we configured earlier
* Use the ``delete interfaces ethernet eth# address dhcp`` configuration if any of the interfaces have DHCP enabled
* Use the ``set interfaces ethernet eth# description (description)`` configuration to label the interface with its corresponding Network:
* * ``set interfaces ethernet eth0 description SEC350-WAN``
* * ``set interfaces ethernet eth1 description EAMON-DMZ``
* * ``set interfaces ethernet eth2 description EAMON-LAN``
* Use the ``set interfaces ethernet ethX address IPADDRESS/MASK`` configuration to assign IP addresses and subnet masks to the interfaces:
* * ``set interfaces ethernet eth0 address 10.0.17.125/24``
* * ``set interfaces ethernet eth1 address 172.16.50.2/29``
* * ``set interfaces ethernet eth2 address 172.16.150.2/24``

![image](https://github.com/user-attachments/assets/36721988-72ce-4d8f-a7e5-63f92799cdab)

#### Routing
* Use the ``set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`` configuration to set the default gateway to the Firewall
* * 0.0.0.0/0 indicates all traffic
* Use the ``set system name-server 10.0.17.2`` to set the default DNS server to the Firewall

#### NAT Forwarding
* Use the following Configurations to allow for NAT Forwarding:
* * ``set nat source rule 10 description "NAT FROM DMZ to WAN"`` - Creates the description for the NAT rule
* * ``set nat source rule 10 outbound-interface eth0`` - Assigns the eth0 interface to translate the NAT addresses for traffic going out the network
* * ``set nat source rule 10 source address 172.16.50.0/29`` - Assigns the DMZ network to be translated via the NAT rule
* * ``set nat source rule 10 translation address masquerade`` - Sets the NAT to masquerade, which hides the private IP addresses from the public
#### DNS Forwarding
* Use the following Configurations to allow for DNS Forwarding:
* * ``set service dns forwarding listen-address 172.16.50.2`` -
* * ``set service dns forwarding allow-from 172.16.50.0/29`` -
* * ``set service dns forwarding system`` -

## Web01 (Rocky)
### Networking
* Set Network Adapter to SEC-350-DMZ-eamon.stackpole
* Use ``nmtui`` Network Manager to give the following network configurations

![image](https://github.com/user-attachments/assets/55e60a92-c9c9-4ac1-b5ff-c12a7d16399b)

* (This makes the DMZ firewall interface (172.16.50.2) the default gateway and DNS for Web01)

* Use ``nmtui`` to also change the hostname of the device to "Web01-eamon"
### User Accounts
* Change the default passwords of the default accounts using the ``passwd`` command
* Use the ``adduser eamon`` to create a new user account named "eamon"
* * use the ``usermod -aG wheel eamon`` command to give the user account sudo permissions

### Configuring HTTPD
* Use the ``yum install httpd`` command to install HTTPD
* Use the following ``firewall-cmd`` commands to allow HTTPD on the local firewall: 
* * ``firewall-cmd --permanent --add-service=http``/``firewall-cmd --permanent --add-service=https`` - Allows the HTTP/HTTPS services
* * ``firewall-cmd --permanent --add-port=80/tcp``/``firewall-cmd --permanent --add-port=443/tcp`` - Allows the default ports for HTTP/HTTPS (80/443)
* * ``firewall-cmd --reload`` - saves the changes
### Configuring syslog
* Use the ``yum install syslog`` command to install syslog
* Use the ``vi /etc/rsyslog.d/sec350.conf`` command to create a new configuration file named "sec350.conf" 
* Enter the line ``user.notice @172.16.50.5`` and save the file
* * user= syslog facility
* * notice = syslog priority
* * @ = UDP, @@ = TCP
* * Remote Syslog Server Address


## Log01 (CentOS)
### Networking
* Set Network Adapter to SEC-350-DMZ-eamon.stackpole (for now)
* Use ``nmtui`` Network Manager to give the following network configurations

![image](https://github.com/user-attachments/assets/268fdb24-081b-4700-b384-fbe0db79b8e0)

* Use ``nmtui`` to also change the hostname of the device to "Log01-eamon"

### User Accounts
* Change the default passwords of the default accounts using the ``passwd`` command
* Use the ``adduser eamon`` to create a new user account named "eamon"
* * use the ``usermod -aG wheel eamon`` command to give the user account sudo permissions
### Configuring syslog
* Configure the local Firewall to allow for syslog traffic
* * ``firewall-cmd --permanent --add-port=514/tcp`` and ``firewall-cmd --permanent --add-port=514/udp`` - Allows the ports used for syslog traffic
* Use ``vi /etc/rsyslog.conf`` to enable TCP & UDP syslog reception:

![image](https://github.com/user-attachments/assets/f7b8f9b9-9ce5-4a83-954b-33d8895d937e)

* Use the ``systemctl restart syslog`` command to restart the service
* Use the ``netstat -tupan | grep 514`` command to make sure that the ports are properly listening: 

![image](https://github.com/user-attachments/assets/3a1b5544-2d55-4819-8f75-95a7c5100de1)



# Sources
* https://en.wikipedia.org/wiki/Syslog