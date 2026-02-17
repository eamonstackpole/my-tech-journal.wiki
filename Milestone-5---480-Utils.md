# 480-Utils

Before creating the new 480-Utils Module, we must first clone our repository to the MGMT device and create a new directory called "modules" with another directory called "480-Utils" inside. This is where all the files for our 480-Utils Powershell module will be stored.

<img width="608" height="54" alt="image" src="https://github.com/user-attachments/assets/9c1f622f-b0bd-4d6c-b0d2-d2235cd0c4f2" />

Create Manifest

<img width="1020" height="126" alt="image" src="https://github.com/user-attachments/assets/eea06bd5-9703-4a98-9010-9870121de40c" />

Touch a 480-utils.psm1 file

Go back into base git directory and open VSCode

<img width="461" height="215" alt="image" src="https://github.com/user-attachments/assets/e72e0906-0fc9-4d90-a9e1-016c54d6085f" />

Find $Profile location and open the file

<img width="638" height="76" alt="image" src="https://github.com/user-attachments/assets/8a301e4f-4de4-4516-aab3-39617b4e3f2f" />


Add Module Path to the PSModule Path

<img width="924" height="158" alt="image" src="https://github.com/user-attachments/assets/bb4fb777-0e2e-46f0-b416-95acf252c082" />

Forcibly Import the 480-Utils Module

<img width="872" height="113" alt="image" src="https://github.com/user-attachments/assets/7947ae4f-76c3-4be9-ac2f-6cbd64828f7c" />

Can now use the commands

<img width="486" height="63" alt="image" src="https://github.com/user-attachments/assets/f01566e9-b734-4090-899b-2bdae077f5cd" />

Make Function for connecting to VI Server

<img width="601" height="187" alt="image" src="https://github.com/user-attachments/assets/220c7549-3623-4641-98de-933db4f2613b" />

Use the function to connect

<img width="762" height="178" alt="image" src="https://github.com/user-attachments/assets/4e5350f4-c329-4e40-97e4-ec185a7ee246" />

Make new files 

<img width="548" height="48" alt="image" src="https://github.com/user-attachments/assets/e1d730ee-aa29-4ce6-b10a-d7b8a6b0ad91" />

Add variables to JSON config

Use .ps1 file to check Import-Module for the new module

Create a new function in the module to check the JSON configuration

<img width="742" height="256" alt="image" src="https://github.com/user-attachments/assets/c67c3327-b33a-4065-af5f-8de947b22f04" />

Result of JSON Read

<img width="784" height="173" alt="image" src="https://github.com/user-attachments/assets/c3bbd9d7-2dbf-482d-80fe-5921880ac844" />

Use Conf file to connect using function

<img width="831" height="138" alt="image" src="https://github.com/user-attachments/assets/41e5b8bc-3482-4a79-8a52-5010e735cd62" />

Run

<img width="636" height="85" alt="image" src="https://github.com/user-attachments/assets/e46d582d-6bd3-4e8e-84ba-b167161da4ae" />

Select VM Function

<img width="832" height="526" alt="image" src="https://github.com/user-attachments/assets/cce522bc-c0d9-4e46-bfc7-46161d638886" />

Select VM Test

<img width="709" height="427" alt="image" src="https://github.com/user-attachments/assets/a95f883e-ad0d-4e1b-9ff1-9363a961244b" />




Create a Linked VM using the Functions made

<img width="833" height="466" alt="image" src="https://github.com/user-attachments/assets/2624d6af-3d39-456d-92e5-5fc2bc7bf9ba" />

In ESXI Client

<img width="401" height="39" alt="image" src="https://github.com/user-attachments/assets/9f23fc2e-a39e-475c-8353-47850a180ce1" />


# Notes
* Powershell Module
* Connect and go through authentication and authorization
* Query the environment
* Automate changes to environment



Add Comments and documentation to script