# Summary
* In this lab, we learned how to set up multiple VLANs across multiple switches and configure a Router on a Stick to allow those VLANs to communicate with each other.
# Commands & Instructions
* [How to Set Up a Router on a Stick](https://www.grandmetric.com/knowledge-base/design_and_configure/router-on-a-stick-approach-cisco-configuration/)
## How to set up a VLAN
* conf t
* vlan #
* name (Name for VLAN)
* exit
## How to set up Access Ports
* int (interface for access port)
* switchport access mode
* switchport access vlan #
* end
## How to set up Trunk Ports
* conf t
* int (interface for trunk port)
* switchport mode trunk
* switchport trunk allow vlan # - # (range of VLAN numbers)
## How to 
# Problems & Troubleshooting
* I had issues with my first VLAN becoming native, the way to fix this is to "no encapsulation dot1q (VLAN #)" then re-encapsulate the VLAN and reassign the default gateway.  
# Questions
## Part 1
* **Screenshot of ENG-PC1 pinging ENG-PC2 (2 Points)**

![Capture2](https://user-images.githubusercontent.com/113706361/229830220-699c2fab-7bb2-49f2-b6c3-fdbdac8038ae.PNG)

* **Screenshot of MKT-PC2 pinging MKT-PC3 (2 Points)**

![Capture3](https://user-images.githubusercontent.com/113706361/229830258-d229bda5-05ea-41fb-81e6-a54018b18269.PNG)

* **Screenshot of ACT-PC1 pinging ACT-PC3 (2 Points)**

![Capture](https://user-images.githubusercontent.com/113706361/229829964-659209fd-e996-4e89-b648-29833c806c8e.PNG)
* **Answer to question: Why can't PC's on different VLANs ping one another? (3 Points)**
* * The different VLANs cannot ping one another because they are on different LANs/Broadcast domains and have no route to communicate with the other LANs.

## Part 2
* **Submit: Screenshot of ENG-PC1 pinging ACT-PC3**

![Capture4](https://user-images.githubusercontent.com/113706361/229837099-ebc5f072-824e-4419-89a5-d7139587dd85.PNG)
