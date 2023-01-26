## Summary
In this lab we identified the different addresses our machine had and how to send and trace pings sent to other addresses.
## Commands
* ipconfig - shows basic network information such as your IPV4 address and default gateway
* ipconfig /all - shows the basic network information plus more such as your physical (MAC) address and DNS servers
* ping (IP address / DNS name) - sends a small amount of packets to the address to check connectivity
* tracert (IP address / DNS name) - traces the path your packets take from your machine to the designated address
* nslookup - used to find a Domain name or IP addresses
## Problems & Troubleshooting
Didn't really have any issues other than that I had no one to my left or right to ping their address for part 12, but I managed to ask another student for their address and it worked.
## Questions
### Part 1
**8. Fill in the following information for your Ethernet Adapter (1 Point):**
* IPv4 Address: 192.168.1.139
* Subnet Mask: 255.255.255.0
* Default Gateway: 192.168.1.250

![ipconfig](https://user-images.githubusercontent.com/113706361/214953162-171fb962-f8f9-4b0d-be79-2df1b03a579c.png)

**9. Run the command ipconfig /all. Fill in the following information: (1 Point)**
* Physical Address(of your active port): 00-0C-29-15-1B-48
* DNS Servers: 192.168.4.3, 192.168.4.4, 192.168.4.5

![ipconfigall](https://user-images.githubusercontent.com/113706361/214953510-7eed6342-9ca1-47f5-85f5-7133fa001a2b.png)

**10. To test connectivity, we often use the IPv4 address of your default gateway (i.e. ping 192.168.0.1 where 192.168.0.1 is the address you wrote down in 8-3.) Take Screenshot of Successful Ping of Default Gateway: (1 Point)**
 
![ping1](https://user-images.githubusercontent.com/113706361/214953890-908a2c5e-bf41-4b36-8483-0c79a16888c9.png)

**11. Now test connectivity to an outside source. Run the command ping www.google.com. Take Screenshot of Successful Ping of www.google.com: (1 Point)**

![ping2](https://user-images.githubusercontent.com/113706361/214954042-9a367bd4-1adc-4e61-b790-c28c33bd185d.png)

**12. Ping the IP address of the person to your right or left. How are the results different from pinging Google?(1 Point)**

![ping3](https://user-images.githubusercontent.com/113706361/214954215-32d34f31-e959-4fc5-8169-922622d3948c.png)
* The Results were different in that this ping timed out and lost 100% of the packets while the ping to google connected and 0% of the packets were lost.

### Part 2
**1. Run the command tracert google.com (in Unix-like OS this is traceroute). This command will report each router encountered between your workstation and google.com **

**2. How many hops were there between you and google? What are the names of the routers? Add screen capture: (1 Point) **

![tracert](https://user-images.githubusercontent.com/113706361/214954721-87789c53-6a51-434e-9e7a-e3caad74524e.png)

**3. Run the command nslookup. This command line tool is used to querying the Domain Name System (DNS) to obtain domain name or IP address mapping or for any other specific DNS record. This should leave you with a prompt of “>”.**
**4. Answer the following: **
*** Type bing.com **
*** How many IP addresses are assigned to bing.com? **
* * There are 3 addresses assigned to bing.com
*** Take a screenshot of the cmd window and submit: (1 point)**

![lookup1](https://user-images.githubusercontent.com/113706361/214955181-fbd67b5a-59b9-4509-8cbd-365ceee9cbe0.png)

**5. Answer the following: **
*** Type champlain.edu **
*** How many IP addresses are assigned to bing.com? **
* * There is 1 address assigned to champlain.edu
*** Take a screenshot of the cmd window and submit: (1 point)**

![lookup2](https://user-images.githubusercontent.com/113706361/214955747-34ee2f8d-3f5b-4433-a0a2-af2eead15794.png)
