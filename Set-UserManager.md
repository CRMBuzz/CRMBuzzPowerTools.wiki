# Set-UserManager #
> Add or assign the Manager for the System User

## Syntax ##
(using Domain Name for OnPrem)

`Set-UserAssignManager [-OrganizationService] <OrganizationService> [-UserDomainAlias] <string> [-ManagerDomainAlias] <string> [<CommonParameters>]`

(Using Primary Email Address for Online)

`Set-UserAssignManager [-OrganizationService] <OrganizationService> [-UserPrimaryEmail] <string> [-ManagerPrimaryEmail] <string> [<CommonParameters>]`


## Description ##
> PowerShell cmdlet to add or assign a manager to the system user.


## Related Commands ##
> [New-OrganizationConnection] (https://github.com/CRMBuzz/CRMBuzzPowerTools/wiki/New-OrganizationConnection)
> 
> [Add-User] (https://github.com/CRMBuzz/CRMBuzzPowerTools/wiki/Add-User)
> 
> Get-User
> 
> Get-UserAccessMembership

## Parameters ##
| Name  | Type | Description | Required? | Pipeline Input | Default Value |
| :-------------: | :-------------: | --------------- | --------:| --------: | :------: |
| OrganizationService  | OrganizationService  | Organization Service created when logging to the CRM Server (New-OrganizationConnection) | True | False | |
| UserDomainAlias  | String  | User Domain Name (AD) "MyDomain\ASaldana" | True | False | |
| ManagerDomainAlias  | String  | Manager Domain Name (AD) "MyDomain\JohnDoe" | True | False | |
| UserPrimaryEmail | String | Email Address for the User (Will be used as the Primary Email Address) | True | False | |
| ManagerPrimaryEmail | String | Manager Email Address for the User  | True | False | |




## Returns ##
>
> Returns nothing
>


## Example 1 ##
> Demonstrate how to Add a System User as Manager passing all values as string  (Email Address - Online)

<pre>
Add-PSSnapin CRMBuzzPowerTools
[string]$connString = Get-Content "C:\POWERSHELL\FinalSCRIPTS\ConnectionString.txt" -Raw
$CRMConn = New-OrganizationConnection  -ConnectionString $connString -Verbose

Set-UserAssignManager -OrganizationService $CRMConn -UserPrimaryEmail "aSaldana@Abedemotrial2015.onmicrosoft.com" -ManagerPrimaryEmail "JohnDoe@Abedemotrial2015.onmicrosoft.com" -Verbose
</pre>

## Example 2 ##
> Demonstrate how to Add a System User as Manager passing all values as string  (Domain Name - OnPrem)

<pre>
Add-PSSnapin CRMBuzzPowerTools
[string]$connString = Get-Content "C:\POWERSHELL\FinalSCRIPTS\ConnectionString.txt" -Raw
$CRMConn = New-OrganizationConnection  -ConnectionString $connString -Verbose

Set-UserAssignManager -OrganizationService $CRMConn -UserDomainAlias "MyDomain\Asaldana" -ManagerDomainAlias "MyDomain\JohnDoe" -Verbose
</pre>

## Example 3 ##
> Demonstrate how to Add a System User as Manager using String Variables (Email Address - OnlIne)

<pre>
Add-PSSnapin CRMBuzzPowerTools
[string]$connString = Get-Content "C:\POWERSHELL\FinalSCRIPTS\ConnectionString.txt" -Raw
$CRMConn = New-OrganizationConnection  -ConnectionString $connString -Verbose
[string]$UserEmailAddress = "AbeSaldana@MyDomain.com"
[string]$ManagerEmailAddress = "JohnDoe@MyDomain.com"

Set-UserAssignManager -OrganizationService $CRMConn -UserPrimaryEmail $UserEmailAddress -ManagerPrimaryEmail $ManagerEmailAddress -Verbose
</pre>

## Example 4 ##
> Demonstrate how to Add a System User as Manager using String Variables (Domain Name - OnPrem)

<pre>
Add-PSSnapin CRMBuzzPowerTools
[string]$connString = Get-Content "C:\POWERSHELL\FinalSCRIPTS\ConnectionString.txt" -Raw
$CRMConn = New-OrganizationConnection  -ConnectionString $connString -Verbose
            [string]$UserDomainAlias = "MyDomain\ASaldana"
			[string]$ManagerDomainName = "MyDomain\JohnDoe"

Set-UserAssignManager -OrganizationService $CRMConn -UserDomainAlias $UserDomainName -ManagerDomainAlias $ManagerDomainName -Verbose
</pre>

## Example 5 ##
> Demonstrate how to Add a manager for the User from a CSV file.
> 
> Under the Scirpts folde use the script called "_**User_ManagerAssigment_Template.ps1**_" the script will require the CSV file "_**CSV_User_ManagerAssigment_Template.csv**_"
>
> Update the CSV with your Values and the Connection String File "_**ConnectionString.txt**_"

