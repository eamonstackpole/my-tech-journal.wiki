# Syslog Organization
## Introduction
## VyOS default password
* The command to change a user's account password can be found in [[VYOS#user-accounts]]
## Chrome Remote Desktop
* To configure Chrome Remote Desktop, first navigate to https://remotedesktop.google.com/headless on the device you want to remote to later.
* Begin the process to set up the computer
* Install Chrome Desktop Remote desktop using one of the downloads listed below:
 
![image](https://github.com/user-attachments/assets/9c21bad7-c93a-4bd8-9542-51753c574e4f)

* Chrome Remote Desktop must then be authorized on the host computer.
* Finally, copy the following command to run on the remote computer to complete the process
![image](https://github.com/user-attachments/assets/7a130d47-5b78-4484-b1d0-d97ecd597c7c)

* After this the device will be available for remote connection

## SSH
## Securing SSH
* The commands to secure SSH against certain users or groups can be found here: [[Securing SSH]]
## SSH Keygen
* How to create and copy an SSH key can be found at [[Git & Linux SSH Script#ssh]]
* Custom Drop-In File
* Configuration for the server (log01): [[syslog#custom-rsyslog-drop-in-file]]
## Authpriv Logging & Forwarding
[[syslog#authpriv-logging--forwarding]]

## Difficulties
### Installing Tree
* Ensure that the Repos have been changed from "mirror" to "vault" 
* Ensure that the baseurls for the different repositories are **NOT** commented (check them all carefully)
