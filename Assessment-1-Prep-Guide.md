# Assessment 1 Prep Guide
## Topology

![image](https://github.com/user-attachments/assets/05166d27-650d-4dae-9548-642f6070fc52)

## New Devices
* traveler02 - WAN workstation
* edge02 - LAN,WAN,DMZ firewall
* nginx02 - DMZ web server
* dhcp02 - LAN DHCP
## Requirements
* All systems should have an accurate hostname. **(DONE)**
* All Linux systems should have a named sudo or administrator user. **(DONE)**
* The two new ubuntu systems do not have a host firewall enabled, this is ok (for now) **(DONE)**
* wks1, mgmt01 should be able to surf the internet. 
* wks1, mgmt01 should be able to navigate to nginx01 
* mgmt01 should be able to ssh to nginx01
* nginx01 and dhcp01 should have wazuh agents installed and be able to connect to wazuh **(DONE)**
* nginx01 should have a custom web page (practice this on jump) **(DONE)**
* traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address.
* traveler should be able to perform ssh keybased authentication with jump.  Traveler is a Windows box, but ssh on powershell is nearly exactly the same as linux to include key generation.  You will need to add a new public key to authorized_keys.
* **dhcp01 should serve a pool of dhcp addresses to the LAN from .100 to .150.**  **(DONE)**
* WKS1 should use dhcp addressing **(DONE)**

# Tips
* Do firewall last so it doesn't mess with things

# Configurations

## Firewall Configuration (edge02)
### Network & Interface Configuration
* Initialize the interfaces using [[vyos]] commands
* SCP the network configuration to edge02 and ``load [filename]``
### Firewall Rulesets & Zones 
* **Ensure everything is set up before applying rulesets!**
* SCP the rulesets configuration to edge02 and ``load [filename]``

## Web Server Configuration (nginx02)
### Network Configuration
* edit using ``sudo nano /etc/netplan/00-installer-config.yaml``
### Nginx Installation
* ``sudo apt-get update``
* ``sudo apt-get install nginx``
### Nginx Configuration
* ``sudo nano /var/www/html/index.html`` and make the page
* ``sudo nano /etc/nginx/sites-enabled/default`` and change the index section to ``index index.html``
* save the file and restart nginx 

![image](https://github.com/user-attachments/assets/d3ecc2c2-b099-4204-8118-4b819e1ac4ab)


### Wazuh Agent Configuration
* Use the Wazuh dashboard and go to "Deploy Agent"
* Fill in the information **(SERVER IP ADDRESS IS FOR THE WAZUH SERVER, NOT AGENT)**
* * If you misconfigure, go to /var/ossec/etc/ossec.conf to fix it manually
* Run the commands & Refresh the agent dashboard

## DHCP Configuration (dhcp02)
### Network Configuration
* edit using ``sudo nano /etc/netplan/00-installer-config.yaml``
### DHCP Installation
* ``sudo apt-get update``
* ``sudo apt-get install isc-dhcp-server``
### DHCP Configuration
* ``sudo nano /etc/dhcp/dhcpd.conf``
* Add the following configuration:

![image](https://github.com/user-attachments/assets/55648d40-2ef1-47ba-8ccb-80ac73609104)

* Save the file and use ``systemctl restart isc-dhcp-server``
### Wazuh Agent Configuration
* Use the Wazuh dashboard and go to "Deploy Agent"
* Fill in the information **(SERVER IP ADDRESS IS FOR THE WAZUH SERVER, NOT AGENT)**
* * If you misconfigure, go to /var/ossec/etc/ossec.conf to fix it manually
* Run the commands & Refresh the agent dashboard

![image](https://github.com/user-attachments/assets/65e4ab25-e01b-4b97-91cf-aad740f405ff)


## Workstation Configuration 1 (traveler02)
### Network Configuration
* Network & Settings 0 -> Change adapter settings -> Ethernet0 -> IPv4 

![image](https://github.com/user-attachments/assets/a582c366-32b0-488a-a003-afce49104b23)

### Hostname Configuration
* About PC -> Rename this PC -> traveler01-eamon -> Restart now

### User Configuration
* lusrmgr.msc --> create user
* Properties --> Member of --> Add --> Administrators
## Workstation Configuration 2 (wks01)
### DHCP configuration
* Go to network adapter --> IPv4 --> Automatically get IP address
* Check via ipconfig /all
* If it hasn't released old IP address, do ``ipconfig /release`` then ``ipconfig /renew``

![image](https://github.com/user-attachments/assets/769be161-f0fb-4abc-a8e9-ff76b9017c34)

### passwordless Windows SSH Key Generation
* Open Powershell and run the command ``ssh-keygen`` and fill out the following information to create the keypair:

![image](https://github.com/user-attachments/assets/a896d32c-cf46-483b-8e93-74a08cf1c007)

* Navigate to the Location to ensure they are there:

![image](https://github.com/user-attachments/assets/bb235d33-0034-44a1-ae11-972742bcf7e3)

* Then SCP the public key to the .ssh directory on the linux device and name the file "authorized_keys"

![image](https://github.com/user-attachments/assets/b532ba6a-d3a8-4906-9878-743bc5c2e8b7)

* Then attempt an SSH from wks01 to the linux machine using the -i to specify the key authentication:

![image](https://github.com/user-attachments/assets/4341a635-a030-4925-842c-de1a7ca166a5)

# Troubleshooting
* If you are having issues connecting to wazuh and networking seems right, use firefox as the browser.

# Sources
* https://nginx.org/en/docs/beginners_guide.html