# Overview
## Install PUTTY
* got to https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html to download PUTTY

* Then go to C:/Program Files/PUTTY/ and select the application seen below
![Screenshot 2023-09-24 143202](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/95fac665-9914-4425-a57a-d16bbd19edbf)
* Enter the Host name of the device and select SSH
* Select Open to remotely connect
## DHCP
### Install
* sudo yum install dhcp
* when prompted type "y"
### Configure
* sudo -i (we are going to be using a lot of sudo)
* vi /etc/dhcp/dhcpd.conf
* Type the following into the file after the comments:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/b28c6893-4000-4396-8f0c-dc220f70e013)

* * **NOTE**: default-lease-time and max-lease-time use seconds as its measurement; this current configuration sets the default to an hour and the maximum to 4 hours.
### Start
* systemctl start dhcpd
* systemctl status dhcpd - to make sure its online/running
* systemctl enable dhcpd

## Firewall
* firewall-cmd --list-all to see what services are active
* firewall-cmd --add-service=dhcp --permanent
* firewall-cmd --reload
* firewall-cmd --list-all again to make sure it has been added to the active services

# Notes
## Things related to DHCP
* UDP