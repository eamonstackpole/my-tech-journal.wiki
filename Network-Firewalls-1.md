# Network Firewalls 1
## Overview
* In this lab we used Zones and firewall rulesets to control traffic across the networks.
### Zone Creation
* Zones are useful as they organize and segment network interfaces. This allows us to apply certain rules to different parts of the network.
* The VyOS commands for configuring zones can be found below:
* [[https://github.com/eamonstackpole/my-tech-journal/wiki/VYOS#zones]]

### Firewall Rulesets
* Firewall Rulesets determine which traffic is allowed on a network.
* The VyOS commands for configuring firewall rulesets can be found below:
* [[https://github.com/eamonstackpole/my-tech-journal/wiki/VYOS#rules]]

### Exporting Configurations
* For easy configuration and also ensuring a backup, firewall configurations can be exported using the commands below:
* [[https://github.com/eamonstackpole/my-tech-journal/wiki/VYOS#exporting-configuration]]
* [FW01 Configurations](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC-350/FW01/fw01.config.week4.txt)
* [FW-MGMT Configurations](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC-350/FW-MGMT/fw-mgmt.week4.txt)


## Process
### Zones
* First we configured zones on FW01 for each interface on the router:
* * ETH0: WAN
* * ETH1: DMZ
* * ETH2: LAN

* We also configured zones on FW-MGMT for each interface on its router:
* * ETH0: LAN
* * ETH1: MGMT

### Firewall Rulesets
#### FW01
##### DMZ-to-LAN
###### Rule 1
* Allow established connections
###### Rule 10
* Wazuh agent communications with Wazuh server
##### DMZ-to-WAN
###### Rule 1
* Allow established connections
##### LAN-to-DMZ
###### Rule 1
* Allow established connections
###### Rule 10
* Allow HTTP traffic to web01
###### Rule 20
* Allow SSH traffic to mgmt01
##### WAN-to-DMZ
###### Rule 1
* Allow established connections
###### Rule 10
* Allow HTTP traffic from WAN to DMZ
##### WAN-to-LAN
###### Rule 1
* Allow established connections

#### FW-MGMT
##### LAN-to-MGMT
###### Rule 1
* Allow established connections
###### Rule 10
* Allows Agent Traffic from MGMT01 to Wazuh
###### Rule 20
* Allows Web Traffic from MGMT01 to Wazuh
###### Rule 30
* Allows SSH Traffic from MGMT01 to Wazuh

##### MGMT-to-LAN
###### Rule 1
* Allow established connections
###### Rule 10
* Allow MGMT to initiate any connection to the LAN
###### Rule 20
* Allow MGMT to initiate any connection to the DMZ

### Associating Rules to Zones
* Format: Zone --> Firewall name
## FW01
### DMZ (Eth1)
* DMZ from LAN --> LAN-to-DMZ
* DMZ from WAN --> WAN-to-DMZ
### LAN (eth2)
* LAN from DMZ --> DMZ-to-LAN
* LAN from WAN --> WAN-to-LAN
### WAN(eth0)
* WAN from DMZ --> DMZ-to-WAN
* WAN from LAN --> LAN-to-WAN
## FW-MGMT
### LAN(eth0)
* LAN from MGMT --> MGMT-to-LAN
### MGMT(eth1)
* MGMT from LAN --> LAN-to-MGMT

## Reflection
* Zones and rulesets were very interesting for me because their structure makes logical sense to me. The main problems I had this lab were finding specific commands or syntax for the commands and also ensuring that all the rulesets are properly configured. For the syntax, I had issues finding documentation for zones and firewall rulesets, which would often describe commands for a different property of the firewall. When it came to configuring rulesets, I misconfigured one ruleset and spend a good amount of time trying to find the issue, so make sure to properly look over each ruleset carefully when troubleshooting. I also once forgot to add the established connections to the firewall ruleset, which caused some issues.