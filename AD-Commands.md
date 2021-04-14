#AD Commands
### Creating a new OU
* New-ADOrganizationalUnit -Name "example name" -Path "DC=Example Domain Controller"
### Moving Users and Computers to a new OU
* Get-ADComputer "workstation name" | Move-ADObject -TargetPath "OU= New OU, DC=DCName, DC=DCname"
* Get-ADUser "user" | Move-ADObject -TargetPath "OU= New OU, DC=DCName, DC=DCname"