# Milestone 6 Part 2 - Ansible Configuration for vyos

## Getting the vyOS config file
SSH to the FW-Blue25 box and run the ``show config`` command. Copy and Paste the configuration file into the new [config.boot.j2](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/ansible/files/vyos/config.boot.j2) file and change the hardcoded information into the variables made in the inventory file from the last milestone.

<img width="933" height="652" alt="image" src="https://github.com/user-attachments/assets/4e87da9d-74a7-406d-80f7-dd745edd8aa8" />


## Ansible Playbook

Create an Ansible Playbook named [vyos-config.yml](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/ansible/vyos-config.yml) and create tasks to set the preferred vyos password, hash it and store it as a variable, and then write and load the config file we wrote to the default boot config on the FW-Blue25 router. Then it finally waits for the configuration to be implemented and reboots the router.

<img width="854" height="481" alt="image" src="https://github.com/user-attachments/assets/c7b70fbd-6e29-4939-be11-7da0e6b81b22" />

## Results

Ansible Playbook Completion

<img width="1274" height="390" alt="image" src="https://github.com/user-attachments/assets/cec943b9-56e5-44ad-8a2f-08d54163e718" />

Get-IP Test

Before 

<img width="644" height="87" alt="image" src="https://github.com/user-attachments/assets/dc198d9d-7c22-4002-a021-71aa821f5d0a" />


After

<img width="702" height="124" alt="image" src="https://github.com/user-attachments/assets/fa5da424-9fdf-4678-a849-ae3497f8c80a" />


Ping Test 

<img width="645" height="206" alt="image" src="https://github.com/user-attachments/assets/6ba199a9-e4fe-4b5a-9bed-9d58e90cbcc5" />
