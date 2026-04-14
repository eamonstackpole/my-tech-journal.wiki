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




# Sources
* https://docs.ansible.com/projects/ansible/latest/collections/ansible/windows/index.html#plugins-in-ansible-windows