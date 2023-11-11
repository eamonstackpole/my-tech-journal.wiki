# Writing Scripts
* Use notepad to write scripts
* $ - used to declare variables
* foreach - for loop
* * brackets then code
* param ([type] $nameofvariable1, [type], $nameofvariable2) - Params
* .ps1 - file extension for PowerShell scripts
* **Set-ExecutionPolicy -Scope CurrentUser RemoteSigned - allows the current user to run scripts**
# Running Scripts & Commands
* .\filename - runs the script
## Alias
* alias - find a command alias
* Set-Alias - changes alias name
## Remote PS Session
* Enter-PSSession -Computername name - creates a Powershell session for the machine
## Invoke Command
* Invoke-Command -Computer Name name -ScriptBlock(command/script) - launches a command on the machine without making a session

# Example: Create AD User & Add them to a Group
## Create User

## Add User to Group



# Notes
* [Add New AD User](https://blog.netwrix.com/2018/06/07/how-to-create-new-active-directory-users-with-powershell/)
* [Add New AD User](https://www.manageengine.com/products/ad-manager/powershell/script-add-new-ad-user.html)
* [Enabling Remote Sessions](https://4sysops.com/wiki/enable-powershell-remoting/)
* [Add Group Member](https://learn.microsoft.com/en-us/powershell/module/activedirectory/add-adgroupmember?view=windowsserver2022-ps)
* [Check Members of a Group](https://community.spiceworks.com/how_to/50409-add-ad-user-to-groups-with-powershell)
