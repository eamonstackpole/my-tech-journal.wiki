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

## How to Create Group policies
* Server Manager --> Tools --> Group Policy Management
* right click OU, select "Create a GPO in this domain, and Link it here..."
* Assign the group its for by adding the group name to the Security Filtering
* * **Authenticated Users are set by default, make sure to remove them!**
* do the same for domain computers
* * go delegation --> advanced --> Domain Computers --> uncheck Apply Group Policy --> select Deny

# Notes
## Preparations for the Great Wipe