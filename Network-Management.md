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

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/6eebb34d-3134-43a9-b3a9-a01da9ef844d)

### WEB01
* Use the following command to install the SMNP Server

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/6b77daef-b247-4157-ab18-1df64851ea08)

* Find the /etc/snmp/snmpd.conf file and copy it into a backup file, then change its name. Create a new empty snmpd.conf file and put the following configurations on it:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/c8044873-cbfb-4cc5-ad30-937938fa59ca)

* Use the following command to check if its properly configured:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/7122a254-9329-453b-999c-b6d4ce695c67)


### FW01
* Check that it is configured correctly using the following command:
![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/3915f59c-f499-4e97-a453-589879274bd9)

### AD01
* Using Add Roles & Features, select and add the SNMP service feature to AD01

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/610788f5-22ec-4045-b982-4f2304378561)


### MGMT01
* Using Add Roles & Features, select and dd the SNMP Tools feature to MGMT01

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/77908add-1458-4e9d-9c61-5b1a4f31b46a)

* Remote into AD01 using Enter-PSSession

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/49162a92-545c-4093-ae86-43f0c2dd7b7e)

* Then Enable Remote Management via Powershell

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/e76fe7df-853c-46f8-9f3f-81f6ab2d3586)

* Then Use Computer Management to limit packets from only nmon01 and the community name SYS265

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/c4436478-f389-4459-b2d4-ba42a849f7ef)


## Checking SNMP
* SSH into Nmon01-eamon
* Run the following command to see how many lines of information there are, in this case there are 12024 lines:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/f6c20b5c-ae5b-4eb1-964d-fd78e6ff35e0)


* Can also run this command to see the system values

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/c6480e7e-fcbd-42cb-8cdd-07b25e1af28b)

* Can also use tcpdump is listen for the query
![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/69f28f17-d925-42f8-98fb-f43d1e327515)


# Notes
## SNMPWalk 
### About
* Used to request SNMP information from the requested machine
### Options
* -Cc : Turns off check for increasing OIDS, which can cause an infinite loop if not careful
* -CE {OID} : Ends the program at a specific OID
* -Ci : Includes a given OID in the search range
* -CI : given OID will be retrieved automatically if the walk returns no useable values
* -Cp : print the number of variables found after the walk
* -Ct : print the wall-clock time it took to get the data after the walk

## Tcpdump
### About
* Prints out the description of the content of packets on a specific network interface
### Options
* -A : Prints each packet in ASCII
* -b : 

# Sources
* [SNMPWalk](https://linux.die.net/man/1/snmpwalk)
* [TCPdump](https://www.tcpdump.org/manpages/tcpdump.1.html)