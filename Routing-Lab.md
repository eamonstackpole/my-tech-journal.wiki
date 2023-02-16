### Summary
* In this lab we learned how to configure a network on packet tracer, how to configure and analyze packets through a sniffer, and observed the difference between switches and hubs.
### Commands & Instructions
* [[CLI Commands]]

### Problems & Troubleshooting
* Had issues connecting my switch and sniffer, I used straight wire when I needed to use crossover wires. To prevent this in the future I should just use the automatic connection wire tool.
### Questions
* Deliverable 1: Build the below network in Packet Tracer. **Screen Capture of networks (1 points)**

![Capture2](https://user-images.githubusercontent.com/113706361/218793100-241c8657-ca69-41cf-840a-3e8e89371414.PNG)

* Configure the IPs on the router interfaces. You will need 3 different network/IPs  **Deliverable 2: Screen capture of router IP settings.  5 points**

![44](https://user-images.githubusercontent.com/113706361/218793229-8b59c44d-bc87-4d81-839c-bd007ab233d9.PNG)

* Once all of the interfaces are configured, try pinging from HELLO! laptop to Ping Me laptop. **Deliverable 3: Screen capture of HELLO! pinging Ping Me. 1 points**

![56](https://user-images.githubusercontent.com/113706361/218793345-beb54cfb-c66c-477f-95cf-e46398c2fbbe.PNG)

* Install sniffer between switch and router. Try pinging from HELLO! laptop to Ping Me laptop and observe packet info. **Deliverable 4: SCREEN CAPTURE of sniffer GUI info. 2 points**

![444](https://user-images.githubusercontent.com/113706361/218793482-af5a2994-0d4e-4601-b068-87e2a62b6d31.PNG)

* Replace switch with a hub and repeat above steps. **Deliverable 5: What was different about the sniffer information when it was connected to a hub? 3 points**
* * I do not see any difference in the packets, however when connected to a hub I only saw ARP and ICMP packets and on the switch I saw STP and DTP packets as well.