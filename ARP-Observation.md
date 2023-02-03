### Summary
* In this lab we learned how to use Wireshark to examine ARP packets and also how IP and MAC addresses cooperate.
### Commands & Instructions
* arp -n: shows the current ARP cache
* arp -d: deletes an entry to the ARP cache
* ip -s -s neigh flush all: clears the entire ARP cache (Linux)
* to set an ARP filter in Wireshark type "arp" in the top bar
* to filter by an ip address you type "ip.addr==(IP address)" in the top bar
### Problems & Troubleshooting
I thought I had some issues with the final ping to the google DNS Server but I was able to match the ARP and the ICMP requests.

### Questions
* 1. Analyze Capture for ARP packets:
* * **Deliverable 1:** Find the ARP broadcast that your computer used to find the gateway's MAC address. Provide a screenshot that shows the source and destination MAC address of this broadcast.

![Screenshot 2023-02-02 201417](https://user-images.githubusercontent.com/113706361/216487566-371b0260-263e-4e4e-acab-b999272764cf.png)

* * **Deliverable 2:** Find the ARP reply from the gateway back to your computer. Provide a screenshot that shows the ARP reply packet indicating the MAC address for your gateway.

![Screenshot 2023-02-02 201518](https://user-images.githubusercontent.com/113706361/216487664-e4cbc856-51cd-4e5c-a8bc-4a29db3935af.png)

* * Deliverable 3: What is the message sent in the ARP Request?  What is the message sent in the ARP Reply?

![Screenshot 2023-02-02 201602](https://user-images.githubusercontent.com/113706361/216487729-9d6218ea-9db9-4313-a3c1-3c1a95997e3e.png)

* 2. Ping another student system on your LAN (We've done this).
* * **Deliverable 4.**  Figure out how to create a display filter for ARP traffic only and provide a screenshot showing any ARP traffic related to your neighbor's system.

![Screenshot 2023-02-02 201840](https://user-images.githubusercontent.com/113706361/216488045-57781309-2173-42e4-ae39-bb2c8b610562.png)

* * **Deliverable 5.**  Using a piece of paper and a pencil/pen or even a whiteboard.  Draw out the sequence of ARP request and Response to and from your neighbor.  Take a picture of this with a mobile device and include it as part of your deliverable.

![Screenshot 2023-02-02 202321](https://user-images.githubusercontent.com/113706361/216489792-c79bb0cb-feee-4d3e-84d9-c193e0c71200.png)

* 3. Stop your current capture and start a new one, dump the arp cache
* 4. Repeat the capture and ping- but this time ping Google's Public DNS server - 8.8.8.8
* * **Deliverable 6.**  This is important.  What do you see in the ARP request and reply? Can you discern the MAC address for the google DNS server or not?  Can you explain what happened?

![Screenshot 2023-02-02 203256](https://user-images.githubusercontent.com/113706361/216489915-c6f94878-1916-4139-bfe9-20085bcaa9ab.png)

* * * The ARP request has the switches IP address and the reply has the switches MAC address. I cannot discern the google DNS server. I cannot explain what happened but I think it has to do with the VMs not being able to directly connect to the other device and router that is involved.