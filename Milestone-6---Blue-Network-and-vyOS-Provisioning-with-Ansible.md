# Milestone 6   Blue Network and vyOS Provisioning with Ansible

## New Module Functions

### New Network & Get-IP
The ``New-Network`` function creates a new virtual network and corresponding virtual port group when given a name for the virtual network and the host that it will be added on. It first creates the virtual switch, which is then stored in a variable to be used when creating the virtual port group associated with that virtual switch. The function names the switch and port group the same thing to better associate the two objects. 

<img width="669" height="127" alt="image" src="https://github.com/user-attachments/assets/7f6cc628-3b41-4b75-b819-913c40362293" />

The screenshot below shows the results of testing of the ``New-Network`` function. 

<img width="814" height="170" alt="image" src="https://github.com/user-attachments/assets/7df5a96c-e4ec-4121-aab8-cc02adb5e8fd" />

The screenshot below shows the newly created virtual network in our ESXI host, further proving that the ``New-Network`` function successfully created a virtual switch and port group.

<img width="370" height="193" alt="image" src="https://github.com/user-attachments/assets/4dfe8db0-18a2-41d5-86bc-50ac1609ffb5" />

<img width="1036" height="309" alt="image" src="https://github.com/user-attachments/assets/c1831525-c741-4126-8e72-b24dbe211215" />


The ``Get-IP`` function prints the first IP and MAC address of a virtual machine when given its name. The function first uses the ``Get-VM`` function to acquire the virtual machine object. Then it acquires the network adapters for the virtual machine and stores the first mac address as a variable. It then acquires the first IP address of the virtual machine and prints both. It has error handling for when the name entered does not correspond with a virtual machine on the host.

<img width="737" height="288" alt="image" src="https://github.com/user-attachments/assets/30e566e2-1b31-4d25-9f97-486418690f53" />

The screenshot below shows the results of testing the ``Get-IP`` function. The first instance successfully prints the first IP and MAC address of the domain controller virtual machine. The second instance has a fictional virtual machine name, which leads to the error message, indicating that the error handling implemented works properly.

<img width="630" height="122" alt="image" src="https://github.com/user-attachments/assets/c3934842-51c7-41d9-afbf-86d6dcdf3d86" />

### PowerOn-VM & PowerOff-VM
The screenshot below shows the ``PowerOn-VM`` and ``PowerOff-VM`` functions, which power on or power off a given virtual machine by name. They work in the same manner, just inversed. First, they check the power status of the given virtual machine. If the powerstatus is already what the function is going to do, whether that be to turn it on or off, it was write a message indicating so and ends the function. Otherwise, the virtual machine is turned on or turned off. 

<img width="647" height="437" alt="image" src="https://github.com/user-attachments/assets/d230199b-1518-4beb-939f-7bb19a2d1220" />

The screenshot below shows the results of the test of the ``PowerOn-VM`` and ``PowerOff-VM`` functions. The first instance indicates that the error handling properly works on the ``PowerOn-VM`` function. The second instance indicates that the ``PowerOff-VM`` function works properly, turning off the virtual machine. The third instance indicates that the ``PowerOn-VM`` function works properly, as the turned off virtual machine is then turned back on. Although not present in the screenshot, the error handling on ``PowerOff-VM`` has been tested and works properly given it shares the same logic as the ``PowerOn-VM`` error handling.

<img width="812" height="364" alt="image" src="https://github.com/user-attachments/assets/0533a064-9727-4be3-9cbf-9ef3e0bb4fe9" />


### Set-Network

The ``Set-Network`` function allows the user to change the virtual network on a network adapter of the given virtual machine. First, it acquires the given virtual machine object based on name, and then acquires all the network adapters on the virtual machine and all the virtual networks present on the host. These network adapters are then listed for the user to select one based on an index. Error handling for out of scope index values is present. Once the network adapter is selected, all the virtual networks are listed for the user to select one based on an index. Again, error handling for out of scope index values is present. The selected network adapter is then modified to be on the selected virtual network. The user is then prompted if they wish to modify another network adapter. If they return yes, the function recursively calls itself and if they return no the function exits.

<img width="1012" height="827" alt="image" src="https://github.com/user-attachments/assets/7e770aff-e2fc-443e-8931-2a755e686dcc" />

The screenshot below shows the ``Set-Network`` function being tested on the newly created "FW-Blue25`` linked virtual machine. In this case, the first network adapter needs to be connected to the 480-Internal network, while the second network adapter needs to be connected to the newly created Blue-25 virtual network. The screenshot shows that the index selection, modification of the network adapter, and recursion all work. 

<img width="810" height="552" alt="image" src="https://github.com/user-attachments/assets/6d1056f5-c691-4ef1-bbc6-d05977b3e06c" />

The screenshot below shows the network adapters of FW-Blue25 on the ESXI Host, which has 480-Internal on the first network adapter and Blue25 on the second network adapter. This confirms that the function worked properly and successfully configured the virtual networks on the virtual machine's network adapters.

<img width="1029" height="428" alt="image" src="https://github.com/user-attachments/assets/d5fe33f7-c0f9-4941-9006-a8e0255b388b" />


## Create Blue-25 Firewall

Use the ``480driver.ps1`` to create a linked clone named "FW-Blue25" based on the "vyos.base" virtual machine using its "Base" snapshot.

<img width="913" height="409" alt="image" src="https://github.com/user-attachments/assets/abe4b603-78d5-4055-881b-33b8507fc93b" />

The screenshot below shows the new FW-Blue25 virtual machine in the ESXI host. confirming that it was created successfully.

<img width="311" height="366" alt="image" src="https://github.com/user-attachments/assets/74807ca9-2862-48e2-be86-98a16bea1db4" />


## Ansible

### Installation
Use the following commands to install Ansible on the MGMT virtual machine.
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```

The screenshot below shows the results of using ansible to determine its version. The return of its version indicates that ansible has successfully been installed.

<img width="951" height="195" alt="image" src="https://github.com/user-attachments/assets/5eb90664-a337-4633-bf9b-9ba011e8d5f9" />

The commands below disables SSH key checking on Ansible creating and modifying an ansible configuration file. 
```
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

### Inventory File

The screenshot below shows the inventory file for our FW-Blue25 virtual machine. It classifies it as part of the "vyos" group, provides the IP, hostname, and MAC address of the device, and creates many variables which will be used to automatically configure the networking on the device. Lastly, it configures ansible's python interpreter to our python3 path.

<img width="1358" height="180" alt="image" src="https://github.com/user-attachments/assets/103b4e29-6854-4e01-af6b-6e97cc597605" />

The screenshot below shows the results of running ansible using the Ping method against our FW-Blue25 inventory. The virtual machine's user is provided and the password must be entered to properly ssh into the device. The test returns a "SUCCESS" status, indicating that ansible and the created inventory file both work properly. 

<img width="1058" height="121" alt="image" src="https://github.com/user-attachments/assets/b32b0f27-1d89-48d2-8c37-2d562b2affb4" />

