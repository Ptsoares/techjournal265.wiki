# Lab Summary 
The goal of this lab is to create an organizational unit, setup a group policy object, and deploy an application.
# Useful Commands and Instructions  
## Creating an OU via PowerShell 
`New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=parker,DC=local" -ProtectedFromAccidentalDeletion $False` will create an OU in parker.local, and will be made **without** the "protect from deletion" option, making it easier to delete in the future if necessary. Here is a link to disable this feature if an OU is created with the option, and you need to delete it (you will be unable to delete the OU without first disabling this option): [techdirectarchive.com](https://techdirectarchive.com/2020/11/19/how-to-delete-ous-organisational-unit-or-container-in-active-directory/)
## Deleting an OU via PowerShell (and any issues) 
`Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=parker,DC=local"` will delete an OU. Remember to follow the link above in case the OU is unable to be deleted initially.
## Moving Items to a new OU (via powershell or GUI) 
`Move-ADObject -Identity "CN=WKS01-PARKER,CN=Test OU,DC=parker,DC=local" -TargetPath "OU=Software Deploy,DC=parker,DC=local"` will move **WKS01-PARKER** from the Test OU to the Software Deploy OU, both of which are contained in parker.local
## Searching the Event Log using PowerShell
In order to quickly find the desired event log in PowerShell, I ran `Get-EventLog` and specified the `-LogName` and `-Source` to be `System` and `"Application Management Group Policy`, respectively. From here, I was able to pick out the log I wanted, and I located the Index number. I was then able to append `-Index "5055"` to the original command, and only get the output for that specific log.
### Alternative to PowerShell: Event Log GUI filter
One of the most efficient ways to find a desired log in Windows event manager is to "Create a custom view". What this does is filter out a specific set of parameters so that you don't have to look through thousands of logs, and instead only look at somewhat relevant content-- for example, I filtered the logs to only include entries from the last hour, and they had to be Windows System logs that were either error or information logs. By doing this, I was able to considerably shrink the pool of logs I had to search through. 
# Problems and Troubleshooting 
The majority of the difficulties I faced in this lab pertained to the file share. After creating it, I had a hard time accessing the file, since the "Network Share" folder came back empty when I clicked on it. To overcome this, I had to input the remote file path, which populated the desired file. I also had to do some digging to figure out how to select the file to apply it to the GPO. Earlier in the lab, I ended up having to research how to disable the "Protect from accidental deletion" option that is selected by default in order to delete an OU. I found out how to copy and paste in and out of PowerShell, as well as how to move OUs. The GUI drag and drop feels much faster, but I can see how a script would be a faster alternative if it was automated and distributed.
# Tech Journal Questions 
N/A