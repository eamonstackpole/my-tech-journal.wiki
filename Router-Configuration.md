# Router Configuration


## Erase Current Configuration
* #erase startup-config
* #reload (say no to changes!)
## Configure Hostname
* (config)# hostname (hostname)
## Disable DNS lookup
* (config)# no ip domain-lookup
## Configure Passwords
### Privileged EXEC mode
* (config)# enable secret (password)
### console & VTY connections
#### Console connections
* (config)# line console 0
* (config-line)# password (password)
* (config-line)# login
* (config-line)# exit
#### VTY connections
* (config)# line vty 0 4
* (config-line)# password (password)
* (config-line)# login
* (config-line)# exit
## Banners
* (config)# banner motd &

## Saving the Configuration
* #copy running-config startup-config