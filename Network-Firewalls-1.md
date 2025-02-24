# Network Firewalls 1
## Overview
* In this lab we used Zones and firewall rulesets to control traffic across the networks.
### Zone Creation
* Zones are useful as they organize and segment network interfaces. This allows us to apply certain rules to different parts of the network.
* The VyOS commands for configuring zones can be found below:
* [[https://github.com/eamonstackpole/my-tech-journal/wiki/VYOS#zones]]

### Firewall Rulesets
* Firewall Rulesets 
* [[https://github.com/eamonstackpole/my-tech-journal/wiki/VYOS#rules]]

### Exporting Configurations
* [[https://github.com/eamonstackpole/my-tech-journal/wiki/VYOS#exporting-configuration]]

## Process
### Zones

### Firewall Rulesets


## Reflection
* Zones and rulesets were very interesting for me because their structure makes logical sense to me. The main problems I had this lab were finding specific commands or syntax for the commands and also ensuring that all the rulesets are properly configured. For the syntax, I had issues finding documentation for zones and firewall rulesets, which would often describe commands for a different property of the firewall. When it came to configuring rulesets, I misconfigured one ruleset and spend a good amount of time trying to find the issue, so make sure to properly look over each ruleset carefully when troubleshooting. I also once forgot to add the established connections to the firewall ruleset, which caused some issues.