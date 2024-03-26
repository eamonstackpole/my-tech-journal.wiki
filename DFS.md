# WIP

# Setting up Server Core

## Sconfig & Joining AD
* Use the sconfig command to configure the network and computer settings
### Network Configuration
* Enter 8 for the Network Settings
* Select the interface listed (it should be 1)
* Configure similiar to below (**MAKE SURE DNS IS CORRECT BEFORE GOING FORWARD**)

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/2da201f9-9abb-4e38-9c5e-bd3bb65ab9ce)

*
# Computer Management & Share Creation
* To enable Computer Management on the Core servers, run the powershell command **Enable-NetFirewallRule -DisplayGroup "Remote Service Management"**

## DFS Management

# Notes
* DFS Replication
* * Primary Member
# Sources
* https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-manage#managing-with-microsoft-management-console
* https://techcommunity.microsoft.com/t5/storage-at-microsoft/the-primary-member-in-dfs-replication/ba-p/423127