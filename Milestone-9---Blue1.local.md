# Milestone 9 - Blue25.local

## DC-Blue25 setup

Blue25 powershell script

<img width="1174" height="120" alt="image" src="https://github.com/user-attachments/assets/5e3b4a35-cbad-445c-b559-07b24ac35cac" />


Configured Static Address

<img width="720" height="286" alt="image" src="https://github.com/user-attachments/assets/7dd58dd8-57c0-4623-9023-b5436b6a6ab0" />


## ADDS Ansible Script

Configure WinRM + Firewall

```
Set-Item WSMan:\localhost\Service\Auth\Basic -Value $true
Set-Item WSMan:\localhost\Service\AllowUnencrypted -Value $true
Restart-Service WinRM
```
Create Inbound Firewall Rule to allow for WinRM traffic on port 5985 through

<img width="425" height="578" alt="image" src="https://github.com/user-attachments/assets/d577425d-4314-4d9d-84bd-d689b77aafa0" />


Playbook Run

<img width="970" height="52" alt="image" src="https://github.com/user-attachments/assets/84526890-4904-4561-a4ea-6e1f1aeb78a4" />


SSH and Test Commands

<img width="1031" height="456" alt="image" src="https://github.com/user-attachments/assets/781e82b6-ba98-48b3-bfc8-69fb93631005" />



# Sources
* https://docs.ansible.com/projects/ansible/latest/collections/ansible/windows/index.html#plugins-in-ansible-windows