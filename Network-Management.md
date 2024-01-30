# Overview

## Configure SNMP on FW
* Log into the web interface for the Pfsense 
* Go to Services --> SMNP
![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/990593b0-308a-43cb-8652-97f2db3744c2)
* Configure it similarly to below:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/f060c7b1-84d8-47f0-b946-6be6b46034ee)
![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/1468ec8f-5d36-4ec3-b877-efe5048a9cd7)
* Then Press the Red Refresh button to reset the firewall
![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/8f9c48de-b6c3-4c9c-8543-fd0a35a5b231)


## Configure NMON1
* For securing root ssh, check [[Securing SSH]]
* **Make sure to remote through MGMT01 either through ssh or PUTTY** 


## Install SNMP on Servers
### NMON01
* Use the following command to install the SMNP Client

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/0a77b520-56a3-4378-aea3-5f74a1f07f85)

# Notes