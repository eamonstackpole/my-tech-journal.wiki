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

![ttttt](https://user-images.githubusercontent.com/113706361/228276783-a7ce726b-c49b-421c-82d2-558e377e5271.PNG)

![qqqqq](https://user-images.githubusercontent.com/113706361/228276803-d232696a-7eb7-4dbe-8330-ba9dc40dc81c.PNG)

* Deliverable: Ping DNS Server successfully from PC1

![yththgf](https://user-images.githubusercontent.com/113706361/228276903-90f6778f-33a5-49f2-8c3a-51a092522371.PNG)

* Deliverable: Ping www.mywebsite.com successfully from PC1 (use the domain name, not IP address)

![dgfgretgt](https://user-images.githubusercontent.com/113706361/228276870-9689e248-a486-47fa-a45d-14b99b94aac1.PNG)
