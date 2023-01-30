## Summary
In this lab we used Wireshark to analyze packets for their IP and MAC addresses.
## Commands & Instructions
* Creating Filters makes it easier to find the packets you want to analyze

## Problems & Troubleshooting
N/A
## Questions

### Part 1
* Inspect the results in Wireshark: Default Gateway Inspection
* * **Click on the ICMP Ping Request packet**
* * * Record: What are the source and destination MAC addresses? (Not IP Addresses):

![Screenshot 2023-01-30 142300](https://user-images.githubusercontent.com/113706361/215575239-710d1d01-a2b8-44cc-bd80-947de47371e7.png)

* * **Click on the ICMP Ping Response packet**
* * * Record: What are the source and destination MAC addresses?

![Screenshot 2023-01-30 142534](https://user-images.githubusercontent.com/113706361/215575679-cc17f62a-fc78-428f-b0ed-8a6d6d5d7e3b.png)

* **Question: What is the MAC address of your workstation's NIC? What is the MAC address of the Default Gateway Router interface (NIC)?**
* * The MAC address of my workstation is 00:0c:29:76:e0:f9 and the MAC address of my default gateway is ac:4b:c8:24:45:81

### Part 2
* Repeat the Wireshark capture of a ping - but this time use [www.timeslive.co.za ](https://www.timeslive.co.za/)(if you are receiving IPv6 addresses, try "ping destination -4")
* **What is the first IPv4 IP address from the site?**

![Screenshot 2023-01-30 142759](https://user-images.githubusercontent.com/113706361/215576184-8b7bd675-6ae1-4af2-9151-383bd6301c8e.png)

* Inspect the results in Wireshark
* * **Click on the ICMP Ping Request packet**
* * * Record: What are the source and destination MAC addresses?

![Screenshot 2023-01-30 142956](https://user-images.githubusercontent.com/113706361/215576513-2096aefc-2338-458f-a57e-5d19b046324d.png)
