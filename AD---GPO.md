# Overview

## Creating & Removing OUs

### Removing OU
* Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=eamon,DC=local"




# Notes
* Get-ADOrganizationalUnit -Filter 'Name -like "*"' | Format-Table Name, DistinguishedName -A
* * Lists all OUs on the domain
# Sources
* 