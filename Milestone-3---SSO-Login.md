# SSO Login

## Update vCenter

To add our Active Directory to the vCenter authentication, we first must update our vCenter version. Login to management portal on port 5480 using root credentials.

<img width="605" height="776" alt="image" src="https://github.com/user-attachments/assets/4ff0823b-4ed7-46e0-9438-eb21cf445e3e" />

Navigate to the "Updates" section to check for any new vCenter updates. As shown in the screenshot below, there were no updates found in our case, however if there were updates select "Stage and Install".

<img width="922" height="534" alt="image" src="https://github.com/user-attachments/assets/ac1393e8-a367-49f4-b01a-662f2e2c37ee" />

**Deliverable 1: Summary Page including the Version**

<img width="934" height="569" alt="image" src="https://github.com/user-attachments/assets/5fd74948-875e-49cb-a2ed-070060f29989" />

## Joining to the Domain

### Syncing Time Settings

Before we connect our vCenter with the Active Directory, we must ensure that they have synced time settings to prevent any authentication issues. Check the AD time settings using ``w32tm /query /status`` command.

<img width="477" height="220" alt="image" src="https://github.com/user-attachments/assets/9fafc8e0-3e43-4df2-b1f1-769d72ec1cc8" />

Change the time settings on Active directory to the NTP server using the following command: ``w32tm /config /manualpeerlist:"pool.ntp.org" /syncfromflags:manual /reliable:yes /update``.

<img width="910" height="37" alt="image" src="https://github.com/user-attachments/assets/d6bc1c97-9817-4b7a-a471-304c44b8f8a7" />

Check the time setting status again to ensure NTP is configured to be the time server, as shown in the screenshot below.

<img width="488" height="213" alt="image" src="https://github.com/user-attachments/assets/6502d866-8280-45d0-8df7-53b40583c2e1" />

To add our Active Directory to vCenter, login to the usual vCenter Client GUI and go to Administration/Single Sign-On/Configuration/Identity Provider and select Active Directory, and then select join AD.

<img width="788" height="284" alt="image" src="https://github.com/user-attachments/assets/f62c20dc-fffd-465f-a616-aafa42d8d901" />

Enter the Domain (yourname.local) and the domain administrator account credentials to authenticate the join.

<img width="574" height="372" alt="image" src="https://github.com/user-attachments/assets/06847de1-3401-4f06-a0b6-daf9a4278e32" />

To save and enable the domain join, we must reboot the vCenter server. Go to vCenter management GUI again and select Actions and Reboot to reboot Vcenter. This will take 5 to 10 minutes to complete and vCenter will not be accessible at this time.

<img width="1148" height="257" alt="image" src="https://github.com/user-attachments/assets/4d651dd2-87d9-46ed-9a52-64ffbdc99e1c" />

After the reboot, double check the Identity Providers to ensure that the domain is listed. If it doesn't appear, add the domain again. (You won't need to reboot).

<img width="852" height="439" alt="image" src="https://github.com/user-attachments/assets/16755c12-f255-4122-ade4-5c6b155591a8" />

To login to vCenter with our domain admin account, we need to add it to the vCenter Administrator group. Go to Users & Groups, select the Administrator Group, then choose the eamon.local domain and type domain admins, and join it. You can also add the individual account instead of the domain admin group depending on your needs.

<img width="861" height="597" alt="image" src="https://github.com/user-attachments/assets/643fe19d-645e-4f0e-a767-0fb33f5d71a0" />


After saving the edits to the Administrator group, you should be able to login using your eamon.local account.

<img width="454" height="446" alt="image" src="https://github.com/user-attachments/assets/1d47c765-c66b-47a6-b2b1-0577f8c0bbb3" />

The screenshot below shows that the login with the Active Directory domain admin account was successful.

<img width="797" height="522" alt="image" src="https://github.com/user-attachments/assets/2ac2f4cc-e17f-44c1-9b1d-c48efc74c591" />
