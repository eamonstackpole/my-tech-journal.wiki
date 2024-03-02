# Overview
* In this lab we learned how to use docker to create containers, specifically a container for wordpress and mariadb.
# Configuring Ubuntu
## IP & Hostname
### Hostname
* There are two options for changing the hostname:
* * **hostnamectl set-hostname new-hostname**
* * **sudo vi** the /etc/hostname and /etc/hosts files

/etc/hostname

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/e7bbcd99-bf93-42c7-87ff-8a6ea8f1a45b)

/etc/hosts

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/c28e62f9-79e9-401d-b9ec-82b17ddecc19)

* **sudo systemctl reboot**
### IP Address & Netplan
* **sudo vi** /etc/netplan/00-installer-config.yaml
* configure it similarly:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/1daac7d6-6666-4088-b515-42a38ea07bfa)

* NOTE(3/2/24): Gateway4 is deprecated, use the following formatting instead:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/90138922-1485-4e14-ae28-e827b468cd6a)

* **sudo netplan apply**
## Securing SSH
* Same as CentOS, check [here](https://github.com/eamonstackpole/my-tech-journal/wiki/Securing-SSH)

## Installing Docker
* **sudo apt update**
* **sudo apt install apt-transport-https ca-certificates curl software-properties-common**
* **curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -**
* **sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"**
* Check to make sure you are downloading using the docker repo and not ubuntu
* **apt-cache policy docker-ce**
* Output should look like this

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/b9cbc2b6-b0bc-4fa0-be80-7ec46627745f)

* **sudo apt install docker-ce**
* Check that it is running using **sudo systemctl status docker**

## Giving an account Docker privileges
* **sudo usermod -aG docker (accountname)**
* use the **group** command to double check you are part of the group

* use the **version** command to see all the information about the version of Docker you are using:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/fa0bb760-b23e-473c-aa30-955acb3756e7)

## Running Docker Commands
* use the **run** command to create containers of images and execute them (if the image is not found it will be downloaded)
![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/9821000c-f2da-43dd-bfee-488f097454b7)

* * the -d option makes it run in the background
* * the -P option makes Docker bind the exposed ports to random ports on the host
## Installing Docker-Compose
* **sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose**
* **sudo chmod +x /usr/local/bin/docker-compose**
* to verify the install and check the version use **docker-compose --version**

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/8e5187de-bce2-4b5e-82ab-6c6f396acedd)

* The **Docker ps** command shows the currently running containers

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/c2f46986-c5d4-4276-a3eb-87c86349bf7c)

# WordPress
* Create the Docker-Compose file using vi **docker-compose.yml**
## Configure Docker-Compose File
* Configure the file similar to below:
![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/e798ce89-7866-4543-865a-7fc01adf1a27)

## Running, Creating, & Closing the Containers
* To create the containers use the command **docker-compose up -d**

* Go to http://IPaddress:8000 to configure and customize the Wordpress

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/35aefcce-139c-482e-9915-e48b0d45f2ad)

* To close the containers use the command **docker-compose down**
# Sources
* [Ubuntu Change Hostname](https://phoenixnap.com/kb/ubuntu-20-04-change-hostname#ftoc-heading-3)
* [Docker Install](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)
* [Docker Run Man](https://docs.docker.com/engine/reference/commandline/container_run/)
* [Docker Wordpress](https://www.hostinger.com/tutorials/run-docker-wordpress)