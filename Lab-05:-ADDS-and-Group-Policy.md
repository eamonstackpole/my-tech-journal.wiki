# Overview

## How to create an Organizational Unit (OU)
* Server Manager --> Tools -> Active Directory Users and Computers
* Right click the Domain --> New --> Organizational Unit
* create an OU named "sys255"
* **NOTE**: You can create OUs within an OU
* Create OUs named Users, Computers, and Groups within the "sys255" OU

## How to create a Global Security Group
* right click on the "Groups" OU --> New --> Group
* Name the group and select "Global" for group scope and "Security" for group type
### How to add users to a Group
* right click on the group --> properties --> members
* select "Add" and type in the users' name then select "Apply"

## How to Create Group Policies
* Server Manager --> Tools --> Group Policy Management
* right click OU, select "Create a GPO in this domain, and Link it here..."
* Assign the group its for by adding the group name to the Security Filtering
* * **Authenticated Users are set by default, make sure to remove them!**
* do the same for domain computers
* * go delegation --> advanced --> Domain Computers --> uncheck Apply Group Policy --> select Deny
### Editing Group Policies
* right click on the Policy and select "Edit"
* It will look like this:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/12eff2b1-12f1-4294-a6bf-d791c0f2fd10)

* Computer settings are applied when workstations turn on, where user settings apply after users login
* find the setting you want to enable and right click on it and select edit
* then select "enabled" and then apply
* For computer settings you might have to force an update to the policy to get it to work:
* * run powershell as administrator on the machine and type the command "gpupdate /force"
# Notes
## Plan for the Great Wipe
![diagram](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/466ac2a3-6c7c-4217-8a06-454e2de47946)
* The current plan is to configure all the networking and cabling before configuring the different services
* Start with the FW01 and the two interfaces, LAN and WAN, then configure the WKS01 networking and finish the firewall (gui) configuration there
* Start configuring the DHCP01 and AD01 networking
* Test networking by conducting tests (pings, wiresharks, etc)
* Once networking has been secured, I will move onto DNS / AD to make future commands (like ssh) easier
* Create A and PTR records for the devices and ensure that DNS works on them
* Once DNS is secured, move onto DHCP, making sure to VIM into the correct file and not create a new one :(
* Test DHCP once configured to make sure it works correctly
