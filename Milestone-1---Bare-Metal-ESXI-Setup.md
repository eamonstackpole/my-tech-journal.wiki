# Milestone 1 - Bare Metal ESXI Setup

## ESXI Installation
Installation Complete
<img width="797" height="602" alt="image" src="https://github.com/user-attachments/assets/869c3705-9528-4101-b33c-792e5b766170" />

Main Page
<img width="803" height="595" alt="image" src="https://github.com/user-attachments/assets/9a2a7a33-42fb-4cf5-928e-59038ea507d4" />


Change Password
<img width="882" height="656" alt="image" src="https://github.com/user-attachments/assets/28bd3146-3fea-469a-8ecb-66995d596854" />

## ESXI Host Client Configurations
### ESXI Host Client
<img width="1024" height="887" alt="image" src="https://github.com/user-attachments/assets/e3f72479-7932-44a9-be84-52dbd95854bb" />

### Datastores & Isos
In my case, I only have one drive on my server so I will only have one datastore. 

<img width="1006" height="195" alt="image" src="https://github.com/user-attachments/assets/fa1c290a-4878-43ef-b046-13ef514c720a" />

Use the Datastore Browser to create a new folder on the datastore for the ISOs that are going to be used for the virtual machines. In this case, we will install three isos, one for vyos, xubuntu, and windows server, from the shared X drive to the ISO folder.
 
<img width="547" height="199" alt="image" src="https://github.com/user-attachments/assets/b61d40e2-7693-4f5c-9fe9-35e18f8c0810" />

### 480-Internal 
Creating the virtual switch

<img width="622" height="310" alt="image" src="https://github.com/user-attachments/assets/1208518f-0aba-4a45-8e59-7be70a7a2ed4" />

Creating the Port Group

<img width="477" height="477" alt="image" src="https://github.com/user-attachments/assets/c8351780-b332-4e16-87c8-4dfded14ff3b" />

Virtual Networks upon Completion:

<img width="622" height="136" alt="image" src="https://github.com/user-attachments/assets/604cf2f3-d5ee-4b86-a881-665b422d0d8c" />


## Creating Virtual Machines

### 480-FW-Eamon Setup & Configuration
#### Creation


Change CDROM to Host Device
<img width="798" height="603" alt="image" src="https://github.com/user-attachments/assets/cd353c8d-69fb-4c0b-91e2-128174e0bd18" />

#### VYOS Configuration
* ``install image`` command

### 480-MGMT-Eamon Setup & Configuration
#### Creation

<img width="620" height="405" alt="image" src="https://github.com/user-attachments/assets/a47eaff5-69c4-4f50-aecb-01848f3b714a" />

Chose the datastore as the storage type

<img width="622" height="395" alt="image" src="https://github.com/user-attachments/assets/991e2fa4-bba8-4498-92c1-89ca3a408829" />

Ensure that the virtual machine has the following settings configured:

<img width="620" height="447" alt="image" src="https://github.com/user-attachments/assets/1ac07ee3-bf32-42ea-ba02-c2fb9e927bf0" />

Under "Hard Disk 1", ensure that the disk is provisioned thin, as _____

<img width="623" height="219" alt="image" src="https://github.com/user-attachments/assets/99bbd2c3-d2d7-40c7-a5b9-4e2fbef1f481" />

Under "CD/DVD Drive 1", ensure that the Media path is for the xubuntu ISO filepath

<img width="623" height="198" alt="image" src="https://github.com/user-attachments/assets/56ad9156-14e3-4aba-a029-ae88ff52b033" />

#### Configuration

# Sources
* [VyOS image installation](https://www.flackbox.com/vyos-router-installation-configuration-tutorial#:~:text=Install%20the%20VyOS%20image%20on%20the%20virtual,(it%20boots%20from%20virtual%20CD%20by%20default.))
* [CyberRange Ubuntu VM Setup Script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh)