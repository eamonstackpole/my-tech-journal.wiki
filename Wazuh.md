# Wazuh

## Introduction
* Wazuh is a free open source SIEM that can detect threats, monitor environments and events, and organizes data into readable formats.
## Installation

### Server
* Run the following command on the Wazuh Server:
* * ``curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i``
* * * **NOTE:** Wazuh version may vary

* Once its finished downloading, it will show credentials for the admin wazuh account
* * **WRITE THIS DOWN AS IT ONLY APPEARS ONCE**

* Navigate to the wazuh server's IP address and login using those credentials to access the main panel

![image](https://github.com/user-attachments/assets/dead0986-e73a-4e4a-80bc-35b898674ecf)

### Agents
* On the main panel, navigate to to the downward arrow near the Wazuh logo and select "Groups" and create as Many groups as necessary for organization
* Then in the same menu select "Agents" and fill in corresponding information about the system and add it to the Group you created
* A command will be provided at the end of the process which when ran on the Agent's machine will install the agent similar to the one shown below:

![image](https://github.com/user-attachments/assets/49f01107-afa4-4bd5-9430-86666aee55df)

* Once completed the Agent will appear under the Agents tab, as shown below:

![image](https://github.com/user-attachments/assets/177dacb3-2e5c-4969-9c4e-f847097309ec)

## Agent Files
### Introduction
* Agent Files store the configuration of the agent, manage file transfers, and contains the agent's data records
### Location
* On Windows devices the default path for agent files is ``C:\Program Files (x86)\ossec-agent\ossec.conf``
* On Linux devices the default path for agent files is ``/var/ossec/etc/ossec.conf``
#### ossec.conf
* This is an example of what the configuration file would look like:

![image](https://github.com/user-attachments/assets/0517eadb-fea0-4be9-85d0-f23389271bc6)

# Troubleshooting Dashboard Issue
* To Solve any issues with the dashboard not loading/being ready, run the following commands on the wazuh server:
* * ``sudo systemctl start wazuh-manager``
* * ``sudo systemctl start wazuh-dashboard``
* * ``sudo systemctl start wazuh-indexer``

# Troubleshooting Wazuh Agent Connection

# Source
* https://www.reddit.com/r/Wazuh/comments/17nlhed/wazuh_dashboard_server_is_not_ready_yet_resolved/


