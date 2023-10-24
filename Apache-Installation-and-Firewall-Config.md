# Apache Installation
* To install Apache, type the command: **yum install -y httpd**
* * "-y" means that its default to yes for options
# Apache Configuration
## Delete the Welcome Page
* First, we must delete the default welcome page provided by Apache using the following command: **rm /etc/httpd/conf.d/welcome.conf**
## Create your own Welcome Page
* To Create our own home page, we must create a new html file using the following command: **cat > /var/www/html/index.html**
* Once created you can edit the page using the command **vi /var/www/html/index.html**
* * Use I to start the edit, then when you are done press ESC then Shift+Z+Z to save and exit
### PHP files
* To create a script for the website, you need to create a php file using the following command: **cat > /var/www/html/index.php**
* Once created you can edit the script using the command **vi /var/www/html/index.php**
* * Use I to start the edit, then when you are done press ESC then Shift+Z+Z to save and exit
* **SEE [[PHP Notes]] for more information on PHP Language**
# Firewall Configuration
* To configure the Firewall to allow for HTTP and HTTPS, type the following commands:
* * **firewall-cmd --add-service=http --permanent** 
* * **firewall-cmd --reload**
* * To make sure it worked, type **firewall-cmd --list-all** to make sure they are under services:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/7749b7e8-a50e-4a41-bc82-8347f6fc9c56)
