# Ncat
Ncat is a general purpose command line tool for reading, writing, redirecting, and encrypting data across a network.

## Commands
* ncat (IP) (port): connects to an IP at that port
* ncat -l (port): sets up a listener at that port
    * -e (program): executes the program upon connection to listened port


## Assisting Commands (not Ncat)
* net users: Get the list of local users
* net view: shows other hosts
* tasklist: lists all running processes
    * tasklist /svc: shows all services
* arp -a : shows other IPs connected to the computer
* wmic useraccount: shows user account details
* systeminfo: shows host information




Sources:
[Ncat Guide](https://nmap.org/ncat/guide/index.html)