# Milestone 9 - Blue25.local

## DC-Blue25 setup

Run the [Blue.ps1](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/Blue25.ps1) script to create a linked clone of the windows server template, set its Network Adapter to the Blue25 virtual network, turn on the virtual machine, then set a static IP of 10.0.5.5 and DNS of 10.0.5.2 using the device's Administrator account.

<img width="1174" height="120" alt="image" src="https://github.com/user-attachments/assets/5e3b4a35-cbad-445c-b559-07b24ac35cac" />


After running the script, login to DC-Blue25 and run ``ipconfig /all`` to make sure the IP address was successfully configured like the screenshot below.

<img width="720" height="286" alt="image" src="https://github.com/user-attachments/assets/7dd58dd8-57c0-4623-9023-b5436b6a6ab0" />


## ADDS Ansible Script

Before running the playbook, we need to configure WinRM on the virtual machine and create a firewall rule allowing for incoming TCP traffic from the WinRM port 5985. WinRM, or Windows Remote Management, allows for us to remotely connect to the device and run powershell scripts, which is necessary for these ansible modules.
SSH into the newly made box and run the following powershell commands:

```
Set-Item WSMan:\localhost\Service\Auth\Basic -Value $true
Set-Item WSMan:\localhost\Service\AllowUnencrypted -Value $true
Restart-Service WinRM
```
Next create the inbound firewall rule to allow for WinRM traffic on port 5985 through.

<img width="425" height="578" alt="image" src="https://github.com/user-attachments/assets/d577425d-4314-4d9d-84bd-d689b77aafa0" />

Create an inventory file called [windows.yml](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/ansible/inventories/windows.yaml) that contains the DC-Blue25 information, necessary variables for creating the new domain, and configure the ansible connection to use WinRM on the correct port.

<img width="539" height="322" alt="image" src="https://github.com/user-attachments/assets/538457f7-0c9b-4788-94c6-f90e278dec85" />


Run the [AD-deploy.yml](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/ansible/AD-deploy.yml) ansible playbook against the windows.yml file. The playbook configures the Administrator password, changes hostname, installs ADDS, creates a forest, sets the DNS forwarder address, and lastly creates a default OU (Organizational Unit) structure.

<img width="970" height="52" alt="image" src="https://github.com/user-attachments/assets/84526890-4904-4561-a4ea-6e1f1aeb78a4" />


Once the playbook is finished, SSH into the Adminstrator or Deployer account and run the following test commands.

<img width="1031" height="456" alt="image" src="https://github.com/user-attachments/assets/781e82b6-ba98-48b3-bfc8-69fb93631005" />



# Sources
* https://docs.ansible.com/projects/ansible/latest/collections/ansible/windows/index.html#plugins-in-ansible-windows