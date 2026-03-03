# Milestone 6   Blue Network and vyOS Provisioning with Ansible

## New Module Functions

### New Network & Get-IP
The ``New-Network`` Function creates a new virtual network and corresponding virtual port group when given a name for the virtual network and the host that it will be added on. It first creates the virtual switch, which is then stored in a variable to be used when creating the virtual port group associated with that virtual switch. The function names the switch and port group the same thing to better associate the two objects. 

<img width="669" height="127" alt="image" src="https://github.com/user-attachments/assets/7f6cc628-3b41-4b75-b819-913c40362293" />

The screenshot below shows the results of testing of the ``New-Network`` function. 

<img width="814" height="170" alt="image" src="https://github.com/user-attachments/assets/7df5a96c-e4ec-4121-aab8-cc02adb5e8fd" />

In ESXI

<img width="370" height="193" alt="image" src="https://github.com/user-attachments/assets/4dfe8db0-18a2-41d5-86bc-50ac1609ffb5" />

<img width="1036" height="309" alt="image" src="https://github.com/user-attachments/assets/c1831525-c741-4126-8e72-b24dbe211215" />


Get-IP Function

<img width="737" height="288" alt="image" src="https://github.com/user-attachments/assets/30e566e2-1b31-4d25-9f97-486418690f53" />

Test

<img width="630" height="122" alt="image" src="https://github.com/user-attachments/assets/c3934842-51c7-41d9-afbf-86d6dcdf3d86" />

### Start-VM & Stop-VM

<img width="647" height="437" alt="image" src="https://github.com/user-attachments/assets/d230199b-1518-4beb-939f-7bb19a2d1220" />

test

<img width="812" height="364" alt="image" src="https://github.com/user-attachments/assets/0533a064-9727-4be3-9cbf-9ef3e0bb4fe9" />


### Set-Network

Set-Network Function

<img width="1012" height="827" alt="image" src="https://github.com/user-attachments/assets/7e770aff-e2fc-443e-8931-2a755e686dcc" />

test

<img width="810" height="552" alt="image" src="https://github.com/user-attachments/assets/6d1056f5-c691-4ef1-bbc6-d05977b3e06c" />

ESXI

<img width="1029" height="428" alt="image" src="https://github.com/user-attachments/assets/d5fe33f7-c0f9-4941-9006-a8e0255b388b" />


## Create Blue-25 Firewall

Use the ``480driver.ps1`` to create a linked clone named "FW-Blue25"

<img width="913" height="409" alt="image" src="https://github.com/user-attachments/assets/abe4b603-78d5-4055-881b-33b8507fc93b" />

ESXI 

<img width="311" height="366" alt="image" src="https://github.com/user-attachments/assets/74807ca9-2862-48e2-be86-98a16bea1db4" />


## Ansible

### Installation
Installs ansible
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```
Disables SSH key checking on Ansible
```
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```
Ansible Version

<img width="951" height="195" alt="image" src="https://github.com/user-attachments/assets/5eb90664-a337-4633-bf9b-9ba011e8d5f9" />


### Inventory File

Inventory file for FW-Blue25
<img width="1358" height="180" alt="image" src="https://github.com/user-attachments/assets/103b4e29-6854-4e01-af6b-6e97cc597605" />

Ansible Ping Test

<img width="1058" height="121" alt="image" src="https://github.com/user-attachments/assets/b32b0f27-1d89-48d2-8c37-2d562b2affb4" />

