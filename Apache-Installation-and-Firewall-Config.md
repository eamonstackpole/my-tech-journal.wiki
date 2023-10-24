# Apache Installation
* To install Apache, type the command: **sudo yum install -y httpd**
* * "-y" means that its default to yes for options
# Apache Configuration
* 
# Firewall Configuration
* To configure the Firewall to allow for HTTP and HTTPS, type the following commands:
* * **firewall-cmd --add-service=http --permanent** 
* * **firewall-cmd --reload**
* * To make sure it worked, type **firewall-cmd --list-all** to make sure they are under services:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/7749b7e8-a50e-4a41-bc82-8347f6fc9c56)
