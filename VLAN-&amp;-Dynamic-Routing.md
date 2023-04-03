# Summary
* In this lab we learned how to setup VLANs on a subnet and also how to create dynamic routing between routers using static and RIP routing.
# Commands & Instructions
* int (Interface Number) . (VLAN number) - how to get into the config for that interface
* encapsulation dot1q (VLAN number) - encapsulates the VLAN
* * after encapsulation, use the IP command to assign it a default gateway
# Problems & Troubleshooting
* All the issues I had were from me forgetting to assign the gateway for a few routers.
# Questions
* Step 5: At the end "Test Machine" should be able to ping PCs 1, 2 and 3. Screen capture command line ping (not PDUs) of "Test Machine" pinging PCs 1, 2, and 3.
* * PC1:
![Screenshot 2023-04-02 220052](https://user-images.githubusercontent.com/113706361/229394969-517267da-2690-4310-bb13-7504237c5814.png)
* * PC2:
![Screenshot 2023-04-02 220125](https://user-images.githubusercontent.com/113706361/229395053-f8688b22-6763-48f2-87ed-fd0852c7aab0.png)
* * PC3:
![Screenshot 2023-04-02 220052](https://user-images.githubusercontent.com/113706361/229395070-b63bbed0-c74d-4629-ad57-fd02a56c5399.png)

* Step 6: Screen Capture the VLAN database from Switch0

![Screenshot 2023-04-02 220052](https://user-images.githubusercontent.com/113706361/229395135-bb730cc1-e308-443f-a96f-39ed52db53e4.png)

