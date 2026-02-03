# Milestone 2.2 - vCenter

## Pre-Vcenter Configurations

Before installing Vcenter on the MGMT box, we need to update its DNS and search domains to the new ones we created last milestone. Set the DNS server address to DC1 and the search domain to eamon.local.

<img width="596" height="533" alt="image" src="https://github.com/user-attachments/assets/7862d247-1e5b-49e1-81d9-757c56d9223e" />

To ensure that there are no syncing issues between the virtual machines and ESXI host, we need to change their time settings to NTP. Go to System then Time & Date, and change ESXI Host Time Settings to NTP. Have it start and stop with the host and configure the NTP server to be pool.ntp.org.

<img width="800" height="363" alt="image" src="https://github.com/user-attachments/assets/a05f65f2-9c35-42c6-ac03-161d962381a3" />

Make a DNS Record for ESXI Host, which in my case is super25, so that the hostname can be queried on the virtual network and possibly prevent potential networking or resolution issues in the VCSA installation process. 

<img width="527" height="270" alt="image" src="https://github.com/user-attachments/assets/b462bf67-4205-4d32-b330-e9bc8e992261" />

To acquire the files needed to install Vcenter, the VSCA ISO needs to be attached and mounted on MGMT1. 

<img width="783" height="285" alt="image" src="https://github.com/user-attachments/assets/e3c9c248-7af4-4e04-a0a5-ef6e98e250c5" />

Once in the mounted drive, navigate to ``/media/champuser/VMWare VCSA/vcsa-ui-installer/lin64`` and run the installer (Use ``--no-sandbox`` option if sandbox is preventing it from running).

<img width="1005" height="180" alt="image" src="https://github.com/user-attachments/assets/ba9e3972-f3d2-493b-85c2-615fb63b9b2d" />

Once you've run the installer, a new GUI will appear on your screen similar to the one in the screenshot below.

<img width="1014" height="685" alt="image" src="https://github.com/user-attachments/assets/f439f90e-1cc3-438b-a9ae-3161824148fa" />

Select the "Install" option and do the following configurations:
* Enter and Accept License agreement
* Enter IP address of ESXI Host and the root credentials for it
* Name vCenter Server VM "vcenter" and create root password for VM
* Stick to default deployment size of Tiny
* Select the only Datastore and use "Thin Disk Mode" or Thin Provisioning
* Configure Network settings as seen in the screenshot below:

<img width="696" height="687" alt="image" src="https://github.com/user-attachments/assets/6397899c-479c-43df-aca7-68ed553d98a5" />

* Review the configurations and hit Finish.

It should begin to Install Stage 1 of VCSA, which should take 10 to 20 minutes.

<img width="954" height="259" alt="image" src="https://github.com/user-attachments/assets/8b6d0182-b369-4fbb-9f5f-6e5f51fff2ca" />

The message in the screenshot below will appear once the first stage installation is complete. 

<img width="967" height="476" alt="image" src="https://github.com/user-attachments/assets/61990d48-e326-49e8-95d1-2bacb6959087" />

Upon pressing continue, do the following configurations:
* Synchronize time with NTP servers (pool.ntp.org)
* Create a new Single Sign On (SSO) domain called "vsphere.local"
* Create a new SSO password for the administrator account (can use same from earlier)
* Opt out of joining VMware's Customer Experience Improvement Program (CEIP)
* Review Configurations and select Finish

It should begin to Install Stage 2 of VCSA, which should take 5 to 10 minutes.

<img width="939" height="251" alt="image" src="https://github.com/user-attachments/assets/b7de41f4-3746-4f19-9c8a-d633dc23931d" />

The message in the screenshot below will appear once the second stage installation is complete. Now you should be able to access the Vcenter virtual machine from the browser.

<img width="913" height="290" alt="image" src="https://github.com/user-attachments/assets/a9f4f143-013c-4220-90c2-d1797300da63" />

Upon navigating to the Vcenter address, login with the SSO credentials created during the installation process.

<img width="503" height="591" alt="image" src="https://github.com/user-attachments/assets/db38fa48-0b0b-4af1-aa27-97e0d819e8ec" />

Upon logging in you will see the main client GUI, as shown in the screenshot below. It is currently empty, so we need to add our ESXI host as a datacenter.

<img width="1109" height="757" alt="image" src="https://github.com/user-attachments/assets/29b85c9d-65d8-4327-9a58-5c384d0dfb22" />

To add a datacenter to Vcenter, right click on "vcenter.eamon.local" and select "New Datacenter".

<img width="573" height="271" alt="image" src="https://github.com/user-attachments/assets/64047877-eece-4564-9ac5-0d290f889a65" />

Right click on "480-Eamon" and select "Add Host". Then enter the IP Address for the ESXI Host.

<img width="1052" height="603" alt="image" src="https://github.com/user-attachments/assets/cd9a81d1-182a-455c-a214-0346e3c391d7" />

Enter the ESXI host root credentials and you will be given a host summary as seen in the screenshot below.

<img width="1056" height="606" alt="image" src="https://github.com/user-attachments/assets/dc1ecf4f-60d1-48e9-84b0-3c3963fa94a5" />

Select Evaulation License, keep Lockdown mode disabled, have the VM Location be in "480-Eamon", and select Finish.

Afterwards you should see the ESXI host and all the VMs on it under the "480-Eamon" datacenter.

<img width="340" height="293" alt="image" src="https://github.com/user-attachments/assets/59843852-d3e7-4770-9882-89e4dfb812b9" />

# Sources