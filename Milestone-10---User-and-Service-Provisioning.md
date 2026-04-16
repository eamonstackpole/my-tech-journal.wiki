# Milestone 10 - User and Service Provisioning

## Bulk Users & Groups

* CSV file here
* Can use a ps1 script in playbook for sorting/creating password

Ansible Playbook run here

Results in AD here

Test Commands
``Get-ADUser -Identity "Name"``

<img width="676" height="523" alt="image" src="https://github.com/user-attachments/assets/b16f269c-23d6-464f-ad59-6b4186ec8fe1" />


``Get-ADPrincipalGroupMembership -Identity "Name" | Select-Object Name``

## File Services

Ansible playbook run here

Show existence of File Share

## Windows Workstation

Ansible playbook run here

Show IP & Domain

Show File Share Access