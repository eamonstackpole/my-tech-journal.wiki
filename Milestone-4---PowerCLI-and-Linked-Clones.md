# PowerCLI & Linked Clones

# Installing PowerCLI & Ansible 
Ansible Installation & Verification
```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```
Ansible Version

<img width="950" height="195" alt="image" src="https://github.com/user-attachments/assets/26060398-d0db-466c-8ce0-d8a03ff35318" />

Write the ansible configuration file

<img width="548" height="95" alt="image" src="https://github.com/user-attachments/assets/79c40e4a-d85a-41ea-85e0-26424b143e92" />


PowerCLI Installation

```
sudo snap install powershell --classic
pwsh
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

Powershell Version

<img width="982" height="140" alt="image" src="https://github.com/user-attachments/assets/438da01d-dafd-4baa-9d1f-da68f176bf29" />

Result of Get-Module VMware.PowerCLI -ListAvailable

<img width="864" height="189" alt="image" src="https://github.com/user-attachments/assets/8915e7ce-e52c-45f9-9066-101dee36ece5" />

Connecting to ESXI Host and getting list of VMs

<img width="718" height="388" alt="image" src="https://github.com/user-attachments/assets/cb216a78-890c-43ec-b7ba-155f350c5e61" />

``sudo apt install remmina onboard``

``sudo snap install code --classic``

# Process of Making a Full Clone based on a Linked Clone (No clean way to explicitly make a full clone of a vm) 
```
#Connect
$vserver="vcenter.range.local"
Connect-VIServer($vserver)
#Source VM
$vm=Get-VM -Name server.2019.base
$snapshot = Get-Snapshot -VM $vm -Name "Base"
$vmhost = Get-VMHost -Name "esxi1.range.local"
$ds=Get-DataStore -Name BASEVM
$linkedname = "{0}.linked" -f $vm.name #the {0} gets replaced by value in -f option
#Create the tempory VM
$linkedvm = New-VM -LinkedClone -Name $linkedName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
#Create the Full VM
$newvm = New-VM -Name "server.2019.base.v2" -VM $linkedvm -VMHost $vmhost -Datastore $ds
#A new Snap Shot
$newvm | new-snapshot -Name "Base"
#Cleanup the temporary linked clone
$linkedvm | Remove-VM
```

<img width="479" height="140" alt="image" src="https://github.com/user-attachments/assets/68e583e9-a746-4d7b-96b9-4e968e819555" />


Linked VM

<img width="1022" height="211" alt="image" src="https://github.com/user-attachments/assets/6e84023e-795d-4c61-9093-b8133038de84" />

Full VM

<img width="476" height="122" alt="image" src="https://github.com/user-attachments/assets/c03a7259-0e20-4f25-b74d-a8043b0a74ab" />

Snapshot

<img width="630" height="128" alt="image" src="https://github.com/user-attachments/assets/3e518812-821b-4c7f-b357-88021bf6f870" />

List of All VMs

<img width="531" height="218" alt="image" src="https://github.com/user-attachments/assets/a860c2b1-9cd2-43c7-bd68-411a70de165f" />

Delete the linked VM

<img width="575" height="194" alt="image" src="https://github.com/user-attachments/assets/48347ae6-1a2e-4069-b3cb-fa16825c6ec8" />

# Organizing the VMs

Go to 480-Eamon, rightclick and select "New Folder" -> "New VM and Template Folder"

<img width="760" height="215" alt="image" src="https://github.com/user-attachments/assets/23cae753-eef8-44e8-9ddd-1c5b117ece25" />

Sort based on if the virtual machine is being used in production or to be a "base template".

<img width="437" height="262" alt="image" src="https://github.com/user-attachments/assets/da0b9ad2-a879-40f5-a3f5-03eecd0e6441" />


# Automating the Creation Process
Use the [cloning script](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/Cloner.ps1) to create full clones for the 480-FW-EAMON Vyos virtual machine and the 480-MGMT-EAMON xubuntu virtual machine. 

<img width="452" height="366" alt="image" src="https://github.com/user-attachments/assets/f6d36282-7ec5-4fb4-b7be-1c296130a509" />


## Notes
* Full Clone vs Linked Clone - Full clones are complete, new, independent copies of a virtual machine, while Linked clones share a portion of their disk space with a parent virtual machine