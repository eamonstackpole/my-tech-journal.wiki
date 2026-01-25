# Milestone 1 - Bare Metal ESXI Setup

## ESXI Installation
To install ESXI, a bootable USB with ESXI on it needs to be plugged into the server. Using software such as [Rufus](https://rufus.ie/en/) or [Ventoy](https://www.ventoy.net/en/index.html), turn a copy of the ESXI ISO on the X Drive into a bootable system on the USB drive. Then plug the USB drive into the server, then access the server via IPMI on your respective address. On IPMI, go under Remote Control and select "IKVM/HTML5" to access the terminal of the server. While the system is booting, press F11 on the virtual keyboard to enter the BIOS menu. In the BIOS menu have the server boot from the plugged in USB and it will start the installation of ESXI.

During installation you will configure the following:
* Select the drive that ESXI will be installed and formatted on (select a high-storage SSD)
* Create a root password (**WRITE THE PASSWORD DOWN BECAUSE IF YOU FORGET IT YOU HAVE TO REINSTALL**)

When the installation is complete, the following screen will be shown:

<img width="797" height="602" alt="image" src="https://github.com/user-attachments/assets/869c3705-9528-4101-b33c-792e5b766170" />

After the reboot, remove the USB drive from the server and have the server boot from the SSD selected earlier if it hasn't already. The following page should appear after the reboot: 

<img width="803" height="595" alt="image" src="https://github.com/user-attachments/assets/9a2a7a33-42fb-4cf5-928e-59038ea507d4" />

After pressing F2, a configuration page should appear. First, ensure that the network interface selected is correct. If the interface does not say "connected", change it to the connected interface. Next, configure the hostname and IPv4 addresses to their respective values.

<img width="882" height="656" alt="image" src="https://github.com/user-attachments/assets/28bd3146-3fea-469a-8ecb-66995d596854" />

Once you have configured everything, reboot the server and try to connect to ESXI using the given IP address.

## ESXI Host Client Configurations
### ESXI Host Client
Once you have accessed the IP address, login to ESXI using the root user and the password created during the installation step. Once logged in, you should see a main page similar to the screenshot below:

<img width="1024" height="887" alt="image" src="https://github.com/user-attachments/assets/e3f72479-7932-44a9-be84-52dbd95854bb" />

### Datastores & Isos
Go to the "Storage" tab and select "New Datastore". If a drive is available to select, create a new datastore. If, like in my case, your server only has one drive on it, you can ignore this step.

<img width="1006" height="195" alt="image" src="https://github.com/user-attachments/assets/fa1c290a-4878-43ef-b046-13ef514c720a" />

Use the Datastore Browser to create a new folder on the datastore for the ISOs that are going to be used for the virtual machines. In this case, we will install three isos, one for vyos, xubuntu, and windows server, from the shared X drive to the ISO folder.
 
<img width="547" height="199" alt="image" src="https://github.com/user-attachments/assets/b61d40e2-7693-4f5c-9fe9-35e18f8c0810" />

### 480-Internal 
Next we need to create a virtual network for our virtual machines to exist on. First we need to create a virtual switch to allow for network access between the virtual machines and other networks. Select the "Networking" tab, switch to the "Virtual switches section", and select "Add standard virtual switch". Configure the virtual switch as shown in the screenshot below. 

<img width="622" height="310" alt="image" src="https://github.com/user-attachments/assets/1208518f-0aba-4a45-8e59-7be70a7a2ed4" />

Next, we need to create a port group that allows our virtual machines to connect to the virtual switch we just created on the 480-Internal virtual network. Switch to the "Port groups" section and select "Add port group". Configure it so that it inherits the everything from the vSwitch, as shown in the screenshot below. This allows for more consistent configurations when more virtual machines are added to the port group.

<img width="477" height="477" alt="image" src="https://github.com/user-attachments/assets/c8351780-b332-4e16-87c8-4dfded14ff3b" />

Once finished, your networking page should look similar to the screenshot below:

<img width="622" height="136" alt="image" src="https://github.com/user-attachments/assets/604cf2f3-d5ee-4b86-a881-665b422d0d8c" />


## Creating Virtual Machines

### 480-FW-Eamon Setup & Configuration
#### Creation
To create the virtual machines, go to the "Virtual Machines" tab and select "Create / Register VM". Configure the operating system settings to match the ones seen in the screenshot below. VyOS is based on Debian, so we will select that as the OS under the Linux OS family.

<img width="626" height="399" alt="image" src="https://github.com/user-attachments/assets/16682786-4d3e-4d25-be34-097850c88c3a" />

Select the datastore as the storage type. If you have multiple datastores, select the drive that the ESXI installation is not on to help prevent any damage if something occurs when configuring the virtual machines. 

When customizing settings, make sure to add an additional network interface so the router can have an interface for both the Freeman WAN and the 480-Internal LAN.

<img width="621" height="391" alt="image" src="https://github.com/user-attachments/assets/dddfaa7d-59c6-48bb-9501-7075110637da" />

Under "Hard Disk 1", ensure that the disk is provisioned thin, as this allows for flexibility with the amount of storage used by the virtual machine, leading to better allocation and potential future expansion. 

<img width="624" height="169" alt="image" src="https://github.com/user-attachments/assets/b42969aa-711f-4ca8-b3d8-410518ca1192" />

Under "CD/DVD Drive 1", ensure that the Media path is for the vyOS ISO filepath so that the virtual machine will boot with VyOS 

<img width="624" height="150" alt="image" src="https://github.com/user-attachments/assets/51855408-8947-41b8-ae4b-3f7e65926362" />

Once the [vyOS configuration](https://github.com/eamonstackpole/my-tech-journal/wiki/Milestone-1---Bare-Metal-ESXI-Setup#480-mgmt-eamon-setup--configuration) is completed, go back into the virtual machine's settings and change CDROM to the host device so that it will boot from the virtual machine's hard drive rather than the installer ISO again.
<img width="798" height="603" alt="image" src="https://github.com/user-attachments/assets/cd353c8d-69fb-4c0b-91e2-128174e0bd18" />

#### VYOS Configuration
After configuring the virtual machine, power it on and login into vyOS using the default credentials vyos:vyos. When in the terminal, use the ``install image`` to install vyOS on the virtual machine's drive. Select the default values throughout the installer and reboot the VM. Before turning the VM back on, make sure the boot drive is changed from the ISO file to the virtual machine's hard drive. Afterwards, make the following configurations on the firewall:
* Assign IP addresses and descriptions to the two interfaces
* Assign DNS servers and configure DNS settings to allow for the 480-Internal to send DNS queries through the gateway
* Configure network translation to allow the virtual machines to access physical networks
* Configure the next hop for all internal network traffic to be the Freeman gateway
* Assign the hostname and change the vyos account password

The basic configuration file can be found [here](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/vyOS%20configs/Command%20Config/base-config.txt). To export the configuration into a text file, use the [following command](https://github.com/eamonstackpole/my-tech-journal/wiki/VYOS#exporting-configuration).

### 480-MGMT-Eamon Setup & Configuration
#### Creation

Configure the operating system settings to match the ones seen in the screenshot below. Xubuntu is a flavor of Ubuntu, so we will select that as the OS under the Linux OS family.

<img width="620" height="405" alt="image" src="https://github.com/user-attachments/assets/a47eaff5-69c4-4f50-aecb-01848f3b714a" />

Just like with 480-FW, select the datastore as the storage type. If you have multiple datastores, select the drive that the ESXI installation is not on to help prevent any damage if something occurs when configuring the virtual machines.

<img width="622" height="395" alt="image" src="https://github.com/user-attachments/assets/991e2fa4-bba8-4498-92c1-89ca3a408829" />

Ensure that the virtual machine has the following settings configured:

<img width="620" height="447" alt="image" src="https://github.com/user-attachments/assets/1ac07ee3-bf32-42ea-ba02-c2fb9e927bf0" />

Similar to 480-FW, under "Hard Disk 1", ensure that the disk is provisioned thin, as this allows for flexibility with the amount of storage used by the virtual machine, leading to better allocation and potential future expansion.

<img width="623" height="219" alt="image" src="https://github.com/user-attachments/assets/99bbd2c3-d2d7-40c7-a5b9-4e2fbef1f481" />

Under "CD/DVD Drive 1", ensure that the Media path is for the xubuntu ISO filepath  so that the virtual machine will boot with Xubuntu.

<img width="623" height="198" alt="image" src="https://github.com/user-attachments/assets/56ad9156-14e3-4aba-a029-ae88ff52b033" />

#### Configuration

##### Xubuntu Installation
Upon installation of Xubuntu, you will be given an Ubuntu desktop UI with a file called "Xubuntu Installer". Run the file and a menu like the one in the screenshot below should appear. Chose default options until you reach the applications section, where you should select the Minimal installation for Xubuntu.

<img width="625" height="416" alt="image" src="https://github.com/user-attachments/assets/ac7360f3-a5e1-4a3b-a6d4-5291827c4f33" />

Then create a new account for the device, creating a new user account and naming the host device.

<img width="622" height="445" alt="image" src="https://github.com/user-attachments/assets/aaff59e7-3db0-4080-b65e-5315c39aefeb" />

Review the configurations on the last page to ensure it is correct before finishing the installation.

<img width="632" height="438" alt="image" src="https://github.com/user-attachments/assets/aaf466ef-e4a2-4931-8411-aec1c586c4a7" />

**Once the device has turned off, make sure to go into the virtual machine's settings and change the CD/DVD Drive 1 from the ISO file to the host device.**

##### Script Setup & Network Configuration
After rebooting and logging into Xubuntu using the account you made, click on the ethernet port icon on the top right of the screen. and select "Edit Connections". Edit the IPv4 settings under Wired Connection 1 to give it the 10.0.17.100 address and have its gateway and DNS server point towards 480-FW-Eamon:

<img width="591" height="524" alt="image" src="https://github.com/user-attachments/assets/3268086b-6540-4b5a-a118-a3a395859726" />

After testing to ensure that you have internet connection, use the ``wget`` command to install a script[2] from the CyberRange that will do some configurations to allow for connections and also install google chrome. After the script is finished running, delete the leftover files made and reboot the system. **If your internet connection or DNS did not work properly, try restarting the NetworkManager service.
## Results
If both virtual machines are configured correctly, you can use a ``tracepath`` command on 480-MGMT to connect to champlain.edu through 480-FW, as shown in the screenshot below.

<img width="543" height="125" alt="image" src="https://github.com/user-attachments/assets/f93d1dba-d396-48c8-8fa9-0f7d88aaa016" />

The final result should show two virtual machines under the ESXI Client:

<img width="621" height="98" alt="image" src="https://github.com/user-attachments/assets/dd98709f-cf11-4645-9fa9-00ca2e79bf7c" />


# Sources
* 1.[VyOS image installation](https://www.flackbox.com/vyos-router-installation-configuration-tutorial#:~:text=Install%20the%20VyOS%20image%20on%20the%20virtual,(it%20boots%20from%20virtual%20CD%20by%20default.))
* 2.[CyberRange Ubuntu VM Setup Script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh)

# [Proof Video](https://drive.google.com/file/d/1fFXhoHkBMSNQBIea6CKrkuBK3YizZawX/view?usp=sharing)