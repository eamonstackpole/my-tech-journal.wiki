# Milestone 2.2 - vCenter

## Pre-Vcenter Configurations

Change DNS to DC1 and set search domain to eamon.local

<img width="596" height="533" alt="image" src="https://github.com/user-attachments/assets/7862d247-1e5b-49e1-81d9-757c56d9223e" />

Change ESXI Host Time Settings to NTP

<img width="800" height="363" alt="image" src="https://github.com/user-attachments/assets/a05f65f2-9c35-42c6-ac03-161d962381a3" />

Make DNS Record for ESXI Host

<img width="527" height="270" alt="image" src="https://github.com/user-attachments/assets/b462bf67-4205-4d32-b330-e9bc8e992261" />

Mount VSCA ISO on MGMT1

<img width="783" height="285" alt="image" src="https://github.com/user-attachments/assets/e3c9c248-7af4-4e04-a0a5-ef6e98e250c5" />

Mount Drive and navigate to /media/champuser/VMWare VCSA/vcsa-ui-installer/lin64 and run the installer (Use --no-sandbox option if sandbox is preventing it from running)

<img width="1005" height="180" alt="image" src="https://github.com/user-attachments/assets/ba9e3972-f3d2-493b-85c2-615fb63b9b2d" />

Select Install Option

<img width="1014" height="685" alt="image" src="https://github.com/user-attachments/assets/f439f90e-1cc3-438b-a9ae-3161824148fa" />

* Enter and Accept License agreement
* Enter IP address of ESXI Host and the root credentials for it
* Name vCenter Server VM "vcenter" and create root password for VM
* Stick to default deployment size of Tiny
* Select the only Datastore and use "Thin Disk Mode" or Thin Provisioning
* Configure Network settings as seen in the screenshot below:

<img width="696" height="687" alt="image" src="https://github.com/user-attachments/assets/6397899c-479c-43df-aca7-68ed553d98a5" />

* Review the configurations and hit Finish

It should begin to Install Stage 1 of VCSA

<img width="954" height="259" alt="image" src="https://github.com/user-attachments/assets/8b6d0182-b369-4fbb-9f5f-6e5f51fff2ca" />

First Stage Installation Complete

<img width="967" height="476" alt="image" src="https://github.com/user-attachments/assets/61990d48-e326-49e8-95d1-2bacb6959087" />

* Synchronize time with NTP servers (pool.ntp.org)
* Create a new Single Sign On (SSO) domain called "vsphere.local"
* Create a new SSO password for the administrator account (can use same from earlier)
* Opt out of joining VMware's Customer Experience Improvement Program (CEIP)
* Review Configurations and select Finish

It should begin to Install Stage 2 of VCSA

<img width="939" height="251" alt="image" src="https://github.com/user-attachments/assets/b7de41f4-3746-4f19-9c8a-d633dc23931d" />

Second Stage Installation Complete 

<img width="913" height="290" alt="image" src="https://github.com/user-attachments/assets/a9f4f143-013c-4220-90c2-d1797300da63" />

Login with credentials

<img width="503" height="591" alt="image" src="https://github.com/user-attachments/assets/db38fa48-0b0b-4af1-aa27-97e0d819e8ec" />

Load into Main Client GUI

<img width="1109" height="757" alt="image" src="https://github.com/user-attachments/assets/29b85c9d-65d8-4327-9a58-5c384d0dfb22" />
