# AD Group Policy and SW Deployment

**Create a "Software Deploy" OU via Active Directories Users and Computers OR PowerShell**

**Create network shares via AD Files and Storage**

Place .msi installers files in the newly created share

## Creating a GPO:

Install Group Policy Management feature on server manager/windows server manager

Edit Group Policy Management feature via tools in AD, and under the new Software Deploy OU create a GPO named "Deploying SW". This GPO can be edited to have software installation, and inside that folder have multiple installer files. 

Any user/computer on the network should have access to this file via the (Z):\ drive

### How to create Organizational Unit in PowerShell:

Use the `New-ADOgranizationalUnit` command
- `New-ADOgranizationalUnit -Name "name of OU to create" -Path "DC=nicholas,DC=local"`

### How to delete Organizational Unit in PowerShell

Use the `Set-ADOrganizationalUnit` command
Double check and confirm that the OU you want to delete is not protected from **accidental deletion** with this command:

- `Set-ADOrganizationalUnit -Identity "OU=OU you want to delete,DC=nicholas,DC=local" -ProtectedFromAccidentalDeletion:$false`

**Now we have the permissions to delete the OU:**

Use `Remove-ADOrganizationalUnit` with the `-Identity`  parameter

- `Remove-ADOrganizationalUnit -Identity "OU=OU you want to delete,DC=nicholas.local" -Confirm:$False`

The specified OU has now been deleted

### How to Move items between an OU:

Use `Move-ADObject` with the `-Identity` and `-TargetPath` parameters

- `Move-ADObject -Identity "CN=(item you want to move),OU=(OU where that item resides),DC=nicholas,DC=local" -TargetPath "OU=(what OU to put the item in),DC=nicholas,DC=local"`

### To Update policies on local machines, run this command in the CMD. 

This will require a post-output restart: 

- `gpupdate /force`

All machines inside the earlier created OU "Software Deploy" will have the specified installations that exist in the GPO. 

These Installations via GPO should be available to view in the Event Viewer GUI or via PowerShell with the Get-EventLog command and some additional parameters        
(-LogName, -InstanceID)






