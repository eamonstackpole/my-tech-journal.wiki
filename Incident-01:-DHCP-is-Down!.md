# Overview
## Install DHCP
* Add Roles & Features on FS01
* * Install DHCP Server Role
* Add Roles & Features on AD01
* * Install Remote Server Administration Tools > Role Administration Tools > DHCP server tools
## Configure Scope
* Go to DHCP Manager
* Server Name > right click IPv4 > New Scope
* Enter Name and Description for Scope
* Enter Range of Scope (150-175) & Subnet mask (255.255.255.0)
* Enter Default gateway and DNS server
* Enter lease duration (1 day)

# Result
* Ipconfig /all result after ipconfig /renew:

![configall](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/6537f360-6e4d-4567-8c28-0a8b1c4c1266)

* Proof of Lease:

![leases](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/593ffc5e-2fc6-43ff-b608-4d67e69cd3c6)

# Notes
* **Install Remote DHCP Role on AD, not FS**