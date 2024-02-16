# Overview
* Use docker-compose to set up and create containers for the ELK stack (Elasticsearch-Logstash-Kibana). 

# What is ELK?


# Configuring Docker-Compose
## Configuration File
* create a file named "compose.yaml" using vi

* Copy the configurations from this [sample file](https://github.com/docker/awesome-compose/blob/master/elasticsearch-logstash-kibana/compose.yaml), which should look like this:

* Save the file using :wq


## Additional Files

## Starting the Containers


## Issues of Space
* If you ever have any errors that state you have run out of space, it is most likely because you have too many images and volumes downloaded. You can delete them using the **prune** command
* * docker system prune -af : the most destructive use of the prune command

# Sources
* [Docker Compose Github](https://github.com/docker/awesome-compose/blob/master/elasticsearch-logstash-kibana/README.md)
