# Milestone 7 - Deploying and Post Provisioning of Blue25 Linux Servers

## Rocky Base VM

Download

<img width="1022" height="498" alt="image" src="https://github.com/user-attachments/assets/703b7183-f56b-4517-a1f0-ab2c84a8597d" />

Name Config

<img width="687" height="330" alt="image" src="https://github.com/user-attachments/assets/89c3fb3c-1999-4137-81af-bfa1ba93af6f" />

Storage Config

<img width="643" height="344" alt="image" src="https://github.com/user-attachments/assets/e53fee1a-5ba6-4f9c-8e20-d0466a419a85" />


Rock Installation

<img width="864" height="625" alt="image" src="https://github.com/user-attachments/assets/8560a6c9-7b5d-457a-a709-03b607bfd910" />

Make deployer account

<img width="812" height="523" alt="image" src="https://github.com/user-attachments/assets/6c2da5db-74d6-43ac-a4b9-1c4789c4a308" />

Sysprep

Used the following [script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh) with the following edits:
* ``rm -f /etc/NetworkManager/system-connections/*.nmconnection`` instead of ``/bin/sed -i '/^\(HWADDR\|UUID\|IPADDR\|NETMASK\|GATEWAY\)=/d' /etc/sysconfig/network-scripts/ifcfg-e*`` because the network scripts is deprecated on the newer versions of Rocky.


Snapshot





## Update Routing for Blue25

New Static Route

<img width="712" height="144" alt="image" src="https://github.com/user-attachments/assets/4d0a55fc-3125-4e17-915f-755b46306167" />


## Create DHCP on Blue25

### Ansible JSON Inventory File

New Ansible file

<img width="556" height="365" alt="image" src="https://github.com/user-attachments/assets/d8b6866c-02a5-4d4c-9385-c4e7f51a533c" />

### DHCP Playbook

<img width="845" height="322" alt="image" src="https://github.com/user-attachments/assets/5718ce07-664c-46e7-a07d-26de0b6d6e2b" />

Result (Cropped due to running with Very Verbose)
<img width="900" height="75" alt="image" src="https://github.com/user-attachments/assets/02ae5c29-1f06-458c-af8a-ddacc44b9ee2" />

IPs of new VMs

<img width="554" height="279" alt="image" src="https://github.com/user-attachments/assets/eb692d77-3467-40ce-82da-9d10e579c583" />


## Post-Provision Rocky 1-3

Linux inventory file

<img width="1024" height="468" alt="image" src="https://github.com/user-attachments/assets/84a55e31-8c46-4139-95ab-0b3c462079f9" />

Rocky Playbook (add link, im not pasting 3 screenshots)



## Post-Provision Ubuntu 1-2
Create linked ubuntu clones, add network interfaces to Blue25 network, get DHCP address

<img width="680" height="231" alt="image" src="https://github.com/user-attachments/assets/783f75de-4439-4019-849a-1699c7d1888b" />

Post Playbook

<img width="644" height="200" alt="image" src="https://github.com/user-attachments/assets/14caba66-cd5b-4774-afa9-8b13b5f7ccdf" />

