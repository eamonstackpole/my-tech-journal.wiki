# Summary
* In this lab we used RIP V2 to have multiple routers share their routing tables with other routers to allow for packets to move between them.
# Commands & Instructions
* **CLI**
* * router rip: Brings you to the router configuration terminal (must be in configuration terminal first)
* * version 2: changes to RIP V2
* * **network ###.###.###.###**: Adds the network address connected to the router to its routing table
# Problems & Troubleshooting
* Only had some issues with putting the wrong network addresses on the wrong routers, but after doublechecking the routers I realized I accidently swapped R1 and R3
# Questions
* **Lab**
* *  Go to R2, exit "config" mode, and type "show ip route".  You should see all of the the networks in the table. **SCREENSHOT**
![Screenshot 2023-03-27 150119](https://user-images.githubusercontent.com/113706361/228040697-b678d714-1664-4768-9290-54d8b9cc0198.png)
* *  Repeat for R1 and R3.

![Screenshot 2023-03-27 150202](https://user-images.githubusercontent.com/113706361/228040893-67926542-4cf2-4031-87be-2b031ede84eb.png)
![Screenshot 2023-03-27 150215](https://user-images.githubusercontent.com/113706361/228040905-7d258a9e-6387-4668-b419-a6dc52480ff4.png)

* **Inspect RIP Activity**
* * Inspect the RIP V2 packet info from R1 to R2

![Screenshot 2023-03-27 150352](https://user-images.githubusercontent.com/113706361/228041216-25eb99fc-656f-45c5-883d-59d65f723b49.png)
* * * Describe what is included in the packet details for the RIP v2 protocol section
* * * * For each network the source router is connected to, it details what type of address it is(Address family), the network address and its subnet mask, then the next network it needs to hop to, and how many total hops are needed to reach the final destination (Metric).
* * Repeat for R3 to R1 

![Screenshot 2023-03-27 150454](https://user-images.githubusercontent.com/113706361/228041438-af80745d-1658-496d-a0c7-290c27a33e0d.png)
* * * * For this packet, the source router is only connected to one other network.The “address family” of 2 shows that this is an IP address. It also shows that the network address is 192.168.10.0 and the subnet mask is 255.255.255.0. The “next hop” shows that in order for the R1 to send something to this address, they need to send it to 10.10.10.2, which is the address of R3 in the network connecting R1 & R3. The “metric” is one, so this indicates that this network is only 1 hop away from R1. 
