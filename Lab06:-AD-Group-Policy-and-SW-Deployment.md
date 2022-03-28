# Lab Summary 
The goal of this lab is to create an organizational unit, setup a group policy object, and deploy an application.
# Useful Commands and Instructions  

## Creating an OU via powershell 
`New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=parker,DC=local" -ProtectedFromAccidentalDeletion $False` will create an OU in parker.local, and will be made **without** the "protect from deletion" option, making it easier to delete in the future if necessary. Here is a link to disable this feature if an OU is created with the option, and you need to delete it (you will be unable to delete the OU without first disabling this option): [techdirectarchive.com](https://techdirectarchive.com/2020/11/19/how-to-delete-ous-organisational-unit-or-container-in-active-directory/)
## Deleting an OU via PowerShell (and any issues) 
`Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=parker,DC=local"` will delete an OU. Remember to follow the link above in case the OU is unable to be deleted initially.
## Moving Items to a new OU (via powershell or GUI) 
`Move-ADObject -Identity "CN=WKS01-PARKER,CN=Test OU,DC=parker,DC=local" -TargetPath "OU=Software Deploy,DC=parker,DC=local"` will move **WKS01-PARKER** from the Test OU to the Software Deploy OU, both of which are contained in parker.local
## Searching the Event Log using Powershell

# Problems and Troubleshooting 

# Tech Journal Questions 

