# Overview

## Creating & Removing OUs

### Removing OU
* Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=eamon,DC=local"




# Notes
* Get-ADOrganizationalUnit -Filter 'Name -like "*"' | Format-Table Name, DistinguishedName -A
* * Lists all OUs on the domain
# Sources
* https://learn.microsoft.com/en-us/powershell/module/activedirectory/remove-adorganizationalunit?view=windowsserver2022-ps
* https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adorganizationalunit?view=windowsserver2022-ps