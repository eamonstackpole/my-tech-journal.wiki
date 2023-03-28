# Summary
* In this lab we learned how to set up DHCP on a router to automatically assign IP addresses as well as set up a DNS server
# Commands & Instructions
* ip dhcp pool AnyName - creates a dhcp ip pool for the router
* network ###.###.###.### - select which network it is using dhcp for
* default-router ###.###.###.### - sets the ip for the default router so it doesn't get leased
* dns-server ###.###.###.### - sets the dns server for that router

# Problems & Troubleshooting
* The only issue I had in this lab was I forgot to set up RIP for the routers, but that got resolved quickly
# Questions
* Deliverable: Screenshots of PCs obtaining IP addresses, DNS Server, and Default Gateway with DHCP

* Deliverable: Ping DNS Server successfully from PC1

* Deliverable: Ping www.mywebsite.com successfully from PC1 (use the domain name, not IP address)