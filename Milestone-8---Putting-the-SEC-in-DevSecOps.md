# Milestone 8 - Putting the SEC in DevSecOps

## VM Setup
Create a full clone of the Ubuntu template

<img width="1182" height="477" alt="image" src="https://github.com/user-attachments/assets/8c521a35-013e-4fb1-a7ae-2a1ee92227b9" />

Change Network Adapter to Blue25

<img width="777" height="333" alt="image" src="https://github.com/user-attachments/assets/9739397f-c843-4e53-9f7b-3ead51e3d989" />

DHCP IP

<img width="653" height="125" alt="image" src="https://github.com/user-attachments/assets/0082f7c0-11a8-497d-a6a3-66561ac993ab" />

Edit Linux YAML file and Ubuntu playbook to run for SIEM Machine only

<img width="545" height="219" alt="image" src="https://github.com/user-attachments/assets/1b62cf2c-812a-425b-97fa-0d288dcf2f8e" />

Playbook host change 

<img width="583" height="165" alt="image" src="https://github.com/user-attachments/assets/33aab24f-0192-4fad-bfbb-84d4009db27c" />

Run the Ubuntu Playbook to allow for further setup

<img width="944" height="379" alt="image" src="https://github.com/user-attachments/assets/74c9ff06-caa2-4899-bcd9-d6216098302a" />


## Ansible Playbooks
### SIEM Creation


Run the [siem-setup.yml](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/ansible/siem-setup.yml) installation playbook.

<img width="984" height="70" alt="image" src="https://github.com/user-attachments/assets/70a6536e-4209-4f9c-9854-97d6a9101d49" />


Login to Kibana

<img width="949" height="572" alt="image" src="https://github.com/user-attachments/assets/0e389569-a415-4041-a603-d8fde04e1a87" />


### Agent Installation

Run the [siem-agent.yml](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/ansible/siem-agent.yml) playbook file.

<img width="1042" height="64" alt="image" src="https://github.com/user-attachments/assets/06d65c24-11c1-43ff-98b2-050c61458849" />


The screenshot below shows the data stream indices before the Agent was installed:

<img width="1004" height="471" alt="image" src="https://github.com/user-attachments/assets/86632454-4516-4207-881f-d049fbbf03ec" />


The screenshot below shows the new data stream indices after the Agent was installed:

<img width="1410" height="441" alt="image" src="https://github.com/user-attachments/assets/6a68324a-bfa0-4600-94db-888e4e8f9a33" />


### Issues with Fleet Server
I ran into some issues installing the Fleet Server using ansible. I attempted to use the -vvv verbosity flag to find the reason why the task would hang, but nothing would be displayed. Given the amount of variables in the installation process and the time remaining, I had to use a standalone Elastic agent instead.

# Sources:
* https://medium.com/@abdullah.pelit/installation-of-elk-stack-version-8-9-with-ansible-aaec8a0f2765
* https://oneuptime.com/blog/post/2026-02-21-ansible-install-elasticsearch/view
* https://www.elastic.co/docs/deploy-manage/users-roles/cluster-or-deployment-auth/built-in-sm
* https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-with-debian-package