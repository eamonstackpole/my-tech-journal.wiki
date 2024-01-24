# Overview
* In this lab we configured the firewall, workstation, active directory, and active directory management devices
## Setting Up Firewall
* See "Configuring Firewall" in [[Lab 01 : Environment Setup]]

## Setting up Windows Workstation
* See "Configuring the Windows Machine" in [[Lab 01 : Environment Setup]]
## Setting up Active Directory
### Configuring Network
* use **sconfig** to change the name, update settings, and network configurations
![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/c77852d0-5fb2-4ad3-beac-6dc0a1f1d7e0)

### Adding Active Directory
* Run the command **Install-WindowsFeature AD-Domain-Services -IncludeManagementTools** to install the Active Directory feature on AD01
* Then use the command **Install-ADDSForest -DomainName eamon.local** to create the eamon.local forest
## Setting up Management Server
### Network Configurations
* you can use **sconfig** or the windows GUI for network adapters to set the network configurations
* * **NOTE** if you use sconfig, sometimes there will be an error due to IPv6 which will prevent you from selecting the adapter, if so enable IPv6 and then disable it once finished
### Configuring Management
* Server Manager --> Manage --> Add Roles & Features to add features to mgmt01
* * Add DNS, DHCP, AD DS, and File services Features 
![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/56329e17-3ed3-4e16-9de3-3edfa2ff0a4a)

### Adding AD01
* Server Manager --> All Servers --> Right click on Add Server --> search for "ad01-eamon" in DNS field
### DNS & User Accounts
* Check "Setting up DNS Records" and "Creating Users" in [[Lab 02 : DNS + ADDS Role]]
## Checking configuration through PowerShell
### Commands
* **Get-ADUser** : Lists information on a requested user or users (can filter based on strings & Properties)
* **Get-ADComputer** : Lists information on requested computer(s) (can be filtered)
* **Get-DnsClientServerAddress** : Lists the address / network adapters of the DNS server
* **Get-DnsServerResourceRecord** : Lists the DNS records (can be filtered by domain, server, and record type)
* **tracert** : traces the route of your network traffic (can select how many hops it goes)
# Notes