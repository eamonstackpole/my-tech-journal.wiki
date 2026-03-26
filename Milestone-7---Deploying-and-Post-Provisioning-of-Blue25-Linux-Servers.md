# Milestone 7 - Deploying and Post Provisioning of Blue25 Linux Servers

## Rocky Base VM

Download the Rocky ISO from the Rocky website and upload to the Host's datastore.

<img width="1022" height="498" alt="image" src="https://github.com/user-attachments/assets/703b7183-f56b-4517-a1f0-ab2c84a8597d" />

Create a new VM named Rocky.base, which will serve as a base template for a Rocky VM.

<img width="687" height="330" alt="image" src="https://github.com/user-attachments/assets/89c3fb3c-1999-4137-81af-bfa1ba93af6f" />

Ensure that the VM is thinnly provisioned, as creating many clones of a thick provisioned VM would eat the datastore's space.

<img width="643" height="344" alt="image" src="https://github.com/user-attachments/assets/e53fee1a-5ba6-4f9c-8e20-d0466a419a85" />


Follow through the Rocky Installation process

<img width="864" height="625" alt="image" src="https://github.com/user-attachments/assets/8560a6c9-7b5d-457a-a709-03b607bfd910" />

When at the page shown in the screenshot below, make a deployer account and optionally also disable the root user for security reasons.

<img width="812" height="523" alt="image" src="https://github.com/user-attachments/assets/6c2da5db-74d6-43ac-a4b9-1c4789c4a308" />

### Sysprep

Used the following [script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh) with the following edits:
* ``rm -f /etc/NetworkManager/system-connections/*.nmconnection`` instead of ``/bin/sed -i '/^\(HWADDR\|UUID\|IPADDR\|NETMASK\|GATEWAY\)=/d' /etc/sysconfig/network-scripts/ifcfg-e*`` because the network scripts is deprecated on the newer versions of Rocky.


### Snapshot
Take a snapshot of the VM while it is shutdown and name it "Base"

## Update Routing for Blue25

Create a new Static Route on the FW-480-Eamon router to allow for the Blue25 network to access the internet and forward all traffic to the Blue25 Firewall.

<img width="712" height="144" alt="image" src="https://github.com/user-attachments/assets/4d0a55fc-3125-4e17-915f-755b46306167" />


## Create DHCP on Blue25

### Ansible JSON Inventory File

Create a new [Blue25FW YAML file](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/ansible/inventories/FW-Blue25-vars.yaml) to store the information needed to connect and configure DHCP on the Blue25-FW.

<img width="556" height="365" alt="image" src="https://github.com/user-attachments/assets/d8b6866c-02a5-4d4c-9385-c4e7f51a533c" />

### DHCP Playbook

The [Blue25-FW Playbook](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/ansible/vyos-blue.yml) uses the vyos.config module to write the commands necessary to set up DHCP on the router directly to the configuration file and save it. 

<img width="845" height="322" alt="image" src="https://github.com/user-attachments/assets/5718ce07-664c-46e7-a07d-26de0b6d6e2b" />

The screenshot below shows the results of the playbook being run. The "changed" status indicates that the configuration file was successfully edited with the new DHCP configurations.

<img width="900" height="75" alt="image" src="https://github.com/user-attachments/assets/02ae5c29-1f06-458c-af8a-ddacc44b9ee2" />

The screenshot below shows the new DHCP IP addresses from the new Rocky VMs on the Blue25 network. This proves that the DHCP configuration was successful.

<img width="554" height="279" alt="image" src="https://github.com/user-attachments/assets/eb692d77-3467-40ce-82da-9d10e579c583" />


## Post-Provision Rocky 1-3

The [Linux inventory file](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/ansible/inventories/linux.yaml) contains the information and variables needed to run the playbooks against both the newly made Rocky and Ubuntu vms. It creates a Linux group, then subdivides it between ubuntu and rocky, assigning different variables per operating system. Each child group lists the DHCP addresses for the virtual machines, and contains their designated hostnames and new static IP addresses. There are also base variables for the linux group that allows to all child groups, containing basic networking configurations and the public key for ssh.

<img width="1024" height="468" alt="image" src="https://github.com/user-attachments/assets/84a55e31-8c46-4139-95ab-0b3c462079f9" />

The [Rocky Playbook](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/ansible/rocky-playbook.yml) copies the SSH public key over to authorized_keys (allowing for passwordless ssh), creates a sudoer entry for the ansible user (allowing for passwordless sudo), and configures the network to assign a static IP address to the device.

The screenshot below shows the new static IP addresses for the Rocky machines.

<img width="666" height="321" alt="image" src="https://github.com/user-attachments/assets/2e2a4930-c06a-4040-8fdb-7f9724534125" />

The screenshot below shows the passwordless ssh connection to ubuntu-1 and passwordless use of sudo.

<img width="757" height="78" alt="image" src="https://github.com/user-attachments/assets/65fe481b-2986-4f96-9749-42791c6c0fd3" />


## Post-Provision Ubuntu 1-2
Create linked ubuntu clones, add network interfaces to Blue25 network, get DHCP address

<img width="680" height="231" alt="image" src="https://github.com/user-attachments/assets/783f75de-4439-4019-849a-1699c7d1888b" />

Just like the rocky one, the [Ubuntu Playbook](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/ansible/ubuntu-playbook.yml) copies the SSH public key over to authorized_keys (allowing for passwordless ssh), creates a sudoer entry for the ansible user (allowing for passwordless sudo), and configures the network to assign a static IP address to the device.

The screenshot below shows the new static IP addresses for the ubuntu machines.

<img width="644" height="200" alt="image" src="https://github.com/user-attachments/assets/14caba66-cd5b-4774-afa9-8b13b5f7ccdf" />

The screenshot below shows the passwordless ssh connection to ubuntu-1 and passwordless use of sudo.

<img width="779" height="419" alt="image" src="https://github.com/user-attachments/assets/a27f3783-fc55-4c53-ab24-db61a137c96a" />


* **IMPORTANT NOTE:** Make sure that the device name when configuring the network is "Wired Connection 1", or it will create another ethernet connection and do the configurations there

<img width="598" height="91" alt="image" src="https://github.com/user-attachments/assets/a276ee6d-54bd-40c2-a7c5-6b9cc36e7782" />


