### Summary
* In this lab we set up a small network with 3 computers and a router which worked as the default gateway. We then used ICMP requests to understand how a MAC address header changes in a packet as it crosses a router.
### Commands & Instructions
* Go to Desktop - IP Configuration to see all the different addresses and settings together
* 'AAAA.AAAA.AAAA >> BBBB.BBBB.BBBB' - indicates that the packet is being sent from the MAC address AAAA.AAAA.AAAA to the MAC address BBBB.BBBB.BBBB.
* In Layer (what the device receives)
* Out Layer (what the device outputs)
### Problems & Troubleshooting
* I had some issues following the simulation and the changes in the MAC addresses, but after going through the process it became a lot clearer.
### Questions
* Assign the following IP addresses and subnet masks to the PCs (you should have instructions for doing this in your Tech Journal): **What is a subnet mask?**
* * A subnet mask is a number that identifies the network portion of an IP address.

* Since we'll be pinging across different networks, we'll need to define the gateway addresses for our PCs. To set the gateway for a PC, choose the Config tab, and then choose 'Settings' in the left-hand menu. You can enter the gateway IP in the 'Gateway' field (make sure the 'Static' button above it is selected). **Define default gateway?**
* * The default gateway is where data traffic is sent if the destination is not in the same LAN or it is unknown.


* Q1: **SUBMIT screenshots of a successful ping between PC0 and PC1 (2 points) and a successful ping between PC0 and PC2 (2 points)**

PC0 → PC1

![Screenshot 2023-02-12 173826](https://user-images.githubusercontent.com/113706361/218341498-32cf1e6c-df2c-4b21-8121-fcca10c263c4.png)

PC0 → PC2

![Screenshot 2023-02-12 173853](https://user-images.githubusercontent.com/113706361/218341518-a9994b4a-361c-439a-abb0-ba4ffcb6534e.png)

* Q2: **SUBMIT answers to the following questions:**
* * What is the Source and Destination MAC address of the packet as it arrives at the switch? (1 point) **SCREEN CAPTURE**

![Screenshot 2023-02-12 174011](https://user-images.githubusercontent.com/113706361/218341577-04b26f95-0b0f-4d91-a4c8-4cccc7d2feb5.png)

* * What is the Source and Destination MAC address of the packet as it leaves the switch? (1 point) **SCREEN CAPTURE**

![Screenshot 2023-02-12 174057](https://user-images.githubusercontent.com/113706361/218341612-d102ab7c-0720-4af3-99c3-535474bb2153.png)

* * **Why does the Destination MAC of the packet arriving at the switch match the Source MAC of the packet leaving the switch?** (3 point)
* * * It matches because the switch was originally the receiver of the packet, so its MAC address was the destination MAC address. When it then sends the packet out to its original destination, it then becomes the sender of the packet and therefore its MAC address becomes the source MAC address.