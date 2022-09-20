# Nmap

Nmap is a network scanning tool that finds hosts and services on a network by sending packets. It is used to find vulnerabilities, check ports, and create and update System inventories.


## Commands
Formatting for a scan: ``sudo nmap -(scan type) (IP Address) ``
* -sS (TCP SYN scan): Scans many ports quickly without completing a connection, making it harder to detect
![ss_scan](https://user-images.githubusercontent.com/113706361/191145210-11d216ec-bad5-4029-9bf6-ab86837c9443.png)
* -sT (TCP connect scan): Scans many ports quickly but also completes the connection, making it easier to detect
* *  SYN scans are preferable to connect scans, use only if you don't have the ability to send packets
![st_scan](https://user-images.githubusercontent.com/113706361/191145293-c876252c-0a70-47c3-b666-dca7e718226a.png)
* -sV (Service detection): Attempts to determine the version of the service running on the port
![sv_scan](https://user-images.githubusercontent.com/113706361/191145424-f2ddc9a8-485d-4f9f-b0bc-f285a4503001.png)

The highlighted part is the version of the service

* -A (OS detection): Enables OS detection, version detection, script scanning, and traceroute
![a_scan](https://user-images.githubusercontent.com/113706361/191145931-d2109131-d9da-4d35-b429-df9730af5300.png)

### Port scans
There are many different ways to do a port scan:

* -p (Port #): Scans for that specific port

![singleportscan](https://user-images.githubusercontent.com/113706361/191145941-a34ffac9-29ea-4bf6-804a-c8b5a6f5ea48.png)

* -p (Port #) - (Port #): Scans ports between the first and last ports.

![multiportscan](https://user-images.githubusercontent.com/113706361/191145957-2e9b3129-564c-4c33-91fd-345f0ae030b2.png)

* -p- : Scans all ports
* Use U: or T: to indicate if the port is UDP or TCP respectively
 
Sources:

[Nmap Website](https://nmap.org/book/toc.html)

[Station X Nmap Cheat Sheet](https://www.stationx.net/nmap-cheat-sheet/)
