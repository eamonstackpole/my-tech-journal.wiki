# Lab Overview

## Configure the Server Core
### Basic Startup Configuration
* use **sconfig** to configure its networking & Name
* to configure Domain, select "Change Domain/Workgroup Membership" (1)
* type in name of domain (eamon)
* type in an admin account (eamon-adm) and enter its password
* login using the domain account
### Add Services and Features
* Manage --> Add Roles and Features
* Select AD02
* Select the following **Features**:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/720f3d4a-a361-4032-87f3-6fa1a3a87b6f)

* Finish the Install
* Add FS01 by right-clicking on "All Servers" and select "Add Server"
* Type in the Name of the server (FS01-EAMON) and add it
* then right click on FS01-EAMON and select "Add Roles and Features"
* This time add the following **Roles**:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/b36e6939-6316-40e5-9325-5f12ccbd03cd)

* Finish the Install
* Go back to the FS01-EAMON Machine and type the following command to allow the File Manager through the Firewall: **netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes**
## Creating a Shared Folder
* Server Manager --> File and Storage Services --> Shares
* right click FS01-EAMON and select "New Share"
* Choose "SMB Quick Share" option
* Keep default of "Select by Volume"
* Name the Share Folder and take note of the paths
## Managing the Shared Folder
* Right click the Shared Folder and go to Properties
* Permissions --> customize permissions --> Share
* Add the group(s) you want to have access to the shared folder
* delete the "Everyone has access to share"

# How to Map Drives using Group Policy

## Creating the Group Policy
* Right Click the OU you want the Policy in
* Name it "[Group Name] - Mapping"
## Configuring the Group Policy
* Right click on the Group Policy and choose "Edit"
* User Configuration --> Preferences --> Windows Settings --> Drive Maps
* right click "Drive Maps" and choose "New" --> "Mapped Drive"
* Configure it similar to below:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/eecc97c7-3ee7-4798-8617-5e16d701d23d)

* Then go to the "Common" settings page
* turn on "Run in logged-on user’s security context" and "Item-level targeting"
* Click on "Targeting" --> "New Item" --> "Security Group"
* Hit the three dots ,"...", and add the Security Group's name
* Hit OK until the settings is closed
* **NOTE:** Make sure to gpupdate /force and restart the user's computer to ensure the Policy is successfully applied
## Sources
* [NetworkProGuide](https://networkproguide.com/using-group-policy-to-map-network-drives/)
* [ActiveDirectoryPro](https://activedirectorypro.com/map-network-drives-with-group-policy/)
* [V2Cloud](https://v2cloud.com/tutorials/how-to-map-network-drives-with-group-policy-gpo)

# Further Study: Mapping
* Mapped Drives: A shortcut for a folder (shared folder) located on another device (server)
* Benefits:
* * Frees up space on the User's computer, can store larger files in a Mapped Drive.
* * Allows multiple people to access the Folder
* * Do not need Internet Access
* Disadvantages:
* * If the Network is down you lose access to those files
* * Allows multiple people to access the Folder
* Drives can be mapped on a Network Level (Domain) or local (Device)
* * might require some access rights to the shared folder for local level
* Possible to get mapped drives on Internet
* * Vulnerability
## Source
* [LifeWire](https://www.lifewire.com/what-is-a-mapped-drive-2625932)