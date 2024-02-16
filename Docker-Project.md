# Overview
* Use docker-compose to set up and create containers for the ELK stack (Elasticsearch-Logstash-Kibana). 

# What is ELK?
* ELK, otherwise known as the ELK stack, is a collection of three programs: Elasticstack, Logstack, and Kibana. These programs together create a set of tools for data collection and analyzation. It is mainly used as a way to store and analyze log files. 

# Configuring Docker-Compose
* Create a directory in your home directory called "elk-compose"
## Configuration File
* enter the "elk-compose" directory and create a file named "compose.yaml" using vi

* Copy the configurations from this [sample file](https://github.com/docker/awesome-compose/blob/master/elasticsearch-logstash-kibana/compose.yaml), then go to the vi console and type the command ":set paste" then right click to paste the configurations
* the file should look similar to this once completed:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/ba700ae1-3721-4d81-bc0b-201f9cb971f8)

* Save the file using :wq


## Additional Files
* Create a directory called "logstash" within the elk-compose directory

* create a file called "nginx.log" and paste the following [log data](https://github.com/docker/awesome-compose/blob/master/elasticsearch-logstash-kibana/logstash/nginx.log) (it may take a while)
* create another directory called "pipeline" in this directory

* Create a file called "logstash-nginx.config" and configure it similar to the following:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/4e3f8e7d-bd12-4c36-a382-5ed88641ab1e)


* You can install the tree repository to inspect the layout of the folder and ensure everything looks similar to below:

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/f12c02ac-cf70-4f2a-bc7d-fadeff0b79f8)

## Starting the Containers
* Once all the files are configured, type **docker compose up -d** to create the ELK containers

* You can use the **docker ps** command to check the wellbeing of the containers and their status

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/058cec96-0271-4477-8029-c662aeb5ca0b)


* You can visit the different programs using http://docker01-yourname:9200, http://docker01-yourname:9600, and http://docker01-yourname:6501/api/status

* **NOTE: Give the containers a few minutes to boot before connecting to them**

* Upon connecting to the website it will send a JSON packet for each of the services:

* Elasticsearch

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/43762eda-f757-4435-9159-cfef98eed664)

* Logstack

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/31021a9e-06c7-40fe-b616-02100cd5cd37)



* Kibana

![image](https://github.com/eamonstackpole/my-tech-journal/assets/113706361/1fcb5060-e7e1-46a9-9fb2-a632a1c5f7a8)

* to stop the containers use the command **docker compose down**

## Issues of Space
* If you ever have any errors that state you have run out of space, it is most likely because you have too many images and volumes downloaded. You can delete them using the **prune** command
* * **docker system prune -af** : the most destructive use of the prune command

# Sources
* [Docker Compose Github](https://github.com/docker/awesome-compose/blob/master/elasticsearch-logstash-kibana/README.md)
