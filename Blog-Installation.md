# Process
## Set up LAMP (Linux, Apache, MySQL, PHP)
### Linux
* [Lab 03: Linux](https://github.com/eamonstackpole/my-tech-journal/wiki/Lab-03%3A-Linux)
### Apache
* [Apache Installation and Firewall Config](https://github.com/eamonstackpole/my-tech-journal/wiki/Apache-Installation-and-Firewall-Config)
### MySQL
* sudo yum install mariadb-server
* sudo systemctl start mariadb
* sudo systemctl enable mariadb.service (so it enables upon bootup)
* sudo mysql_secure_installation (default security settings)
* * select "Y"(Yes) for everything except the database root password
* sudo mysql (to enter mySQL and make sure it works)
### PHP
* sudo yum install
* sudo yum install php php-mysql
* sudo systemctl restart httpd.service
* **NOTE: the PHP might be outdated for Wordpress, if so do the following:**
* yum update
* yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm (Remi Repository for CENTOS7)
* yum-config-manager --enable remi-php81
* yum update
* php -v (to check the version of php)
* * if it isn't 8.1, try installing php again
## Set up Wordpress
### Download and Config
#### Database and Account creation
* mysql -u root -p
* CREATE DATABASE wordpress;
* CREATE USER wordpressuser@localhost IDENTIFIED BY 'password';
* GRANT ALL PRIVILEGES ON wordpress.* TO wordpressuser@localhost IDENTIFIED BY 'password';
* FLUSH PRIVILEGES;
* exit

### Web Final Configs

# Notes
* websiteURL.com/wp-admin - How to access admin page (to edit)

# Sources
* [Wordpress on CENTOS](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7)
* [LAMP on CENTOS](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7)
* [Update PHP](https://linuxstans.com/how-to-install-php-centos/)
* [Remi Repository](https://rpms.remirepo.net/)