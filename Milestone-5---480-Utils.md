# 480-Utils

Before creating the new 480-Utils Module, we must first clone our repository to the MGMT device and create a new directory called "modules" with another directory called "480-Utils" inside. This is where all the files for our 480-Utils Powershell module will be stored.

<img width="608" height="54" alt="image" src="https://github.com/user-attachments/assets/9c1f622f-b0bd-4d6c-b0d2-d2235cd0c4f2" />

A module manifest is then needed to allow our custom module to function. This creates a file named "480-utils.psd1" which contains all the configurations and settings needed for this module to work. The most important configuration is the path for the Root Module, which is the file which contains the majority of the main functions of the module. 

<img width="1020" height="126" alt="image" src="https://github.com/user-attachments/assets/eea06bd5-9703-4a98-9010-9870121de40c" />

The ``New-ModuleManifest`` command does not actually create the RootModule file, so we must use the ``touch`` command to create the 480-utils.psm1 file.

If we open VSCode in the base repository folder, we can see all the new files created.

<img width="461" height="215" alt="image" src="https://github.com/user-attachments/assets/e72e0906-0fc9-4d90-a9e1-016c54d6085f" />

Next we must modify the powershell profile in VSCode to allow for our new custom Module to work in the commandline. We can find its location using the $Profile variable and open the file in VSCode using the ``code`` command.

<img width="638" height="76" alt="image" src="https://github.com/user-attachments/assets/8a301e4f-4de4-4516-aab3-39617b4e3f2f" />

While in the file, add the new custom module path to the PSModule environmental variable path

<img width="924" height="158" alt="image" src="https://github.com/user-attachments/assets/bb4fb777-0e2e-46f0-b416-95acf252c082" />

Forcibly import the 480-Utils module and the new custom module can now be used in our VSCode command line.

<img width="872" height="113" alt="image" src="https://github.com/user-attachments/assets/7947ae4f-76c3-4be9-ac2f-6cbd64828f7c" />

As shown in the screenshot below, we can now run our custom PowerShell functions.

<img width="486" height="63" alt="image" src="https://github.com/user-attachments/assets/f01566e9-b734-4090-899b-2bdae077f5cd" />

Create a function that when given a VI Server connects to it, as shown in the screenshot below.

<img width="601" height="187" alt="image" src="https://github.com/user-attachments/assets/220c7549-3623-4641-98de-933db4f2613b" />

Use the function to connect to our vcenter VIServer. This function also contains a custom message if you are already connected, as shown in the screenshot below.

<img width="762" height="178" alt="image" src="https://github.com/user-attachments/assets/4e5350f4-c329-4e40-97e4-ec185a7ee246" />

Now create two new files: 480driver.ps1 and 480.json. 480driver.ps1 will serve as a main script file for when we wish to create a new virtual machine, while the 480.json file will hold default configurations and values for our functions. 

<img width="548" height="48" alt="image" src="https://github.com/user-attachments/assets/e1d730ee-aa29-4ce6-b10a-d7b8a6b0ad91" />

Add variables to JSON config for default values for the different functions and add their respective values.

<img width="590" height="215" alt="image" src="https://github.com/user-attachments/assets/8f8706a8-d371-4aa7-984d-308aa5e79ad8" />

Add the Import-Module command to the 480driver.ps1 file to import our 480-Utils module. This is necessary to ensure that when the script is run the newest version of the module is used.

In our Root Module file, create a new function to check the JSON configuration file we created, similar to the screenshot below.

<img width="742" height="256" alt="image" src="https://github.com/user-attachments/assets/c67c3327-b33a-4065-af5f-8de947b22f04" />

Running the command should result in acquiring the key pair values stored in the json file.

<img width="784" height="173" alt="image" src="https://github.com/user-attachments/assets/c3bbd9d7-2dbf-482d-80fe-5921880ac844" />

Using this new function, we can add it to our 480driver.ps1 file to pull the default configurations from the json file. We can also use our newly created ``480Connect`` function to connect to our vcenter server, with its value being stored in the configuration file.

<img width="831" height="138" alt="image" src="https://github.com/user-attachments/assets/41e5b8bc-3482-4a79-8a52-5010e735cd62" />

Running the driver will result in a positive connection to the VI Server, as shown in the screenshot below. 

<img width="636" height="85" alt="image" src="https://github.com/user-attachments/assets/e46d582d-6bd3-4e8e-84ba-b167161da4ae" />

Next create the ``Select-VM`` function, which when given a folder will list all the VMs in the folder to be selected from and return the selected VM. The function should look similar to the function in the screenshot below.

<img width="832" height="526" alt="image" src="https://github.com/user-attachments/assets/cce522bc-c0d9-4e46-bfc7-46161d638886" />

Run the function to ensure it works properly as well as properly throws an error upon the input of an invalid index number, as shown in the screenshot below.

<img width="709" height="427" alt="image" src="https://github.com/user-attachments/assets/a95f883e-ad0d-4e1b-9ff1-9363a961244b" />

Create [functions in the Root Module](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/modules/480-utils/480-utils.psm1) that create a Linked or Full VM. Add these functions to the [driver file](https://github.com/eamonstackpole/my-tech-journal/blob/main/SEC480/480driver.ps1) and using user input or default values found in the configuration file create a new linked VM, as shown in the screenshot below. 

<img width="833" height="466" alt="image" src="https://github.com/user-attachments/assets/2624d6af-3d39-456d-92e5-5fc2bc7bf9ba" />

In ESXI Client, we can see the newly created linked VM of our vyos base. This shows that the driver file and all the functions within work properly.

<img width="401" height="39" alt="image" src="https://github.com/user-attachments/assets/9f23fc2e-a39e-475c-8353-47850a180ce1" />


# Notes
* Powershell Module
* Connect and go through authentication and authorization
* Query the environment
* Automate changes to environment



Add Comments and documentation to script