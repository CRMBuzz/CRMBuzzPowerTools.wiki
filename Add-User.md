# Add-User #
> Add a new user to the Organization, (On-Premises Only)

## Syntax ##
`
 Add-User [[-OrganizationService] <OrganizationService>] [-DomainName] <string> [-FirstName] <string> [-LastName] <string> [-Title] <string> [-EmailAddress] <string> [-Version] <string> [<CommonParameters>]
`


## Description ##
> PowerShell cmdlet to add a new user in the organization, this is only for On-Premises installation, Not used for CRM Online, CRM Online requires to add the user to the Office 365 license first


## Related Commands ##
> [New-OrganizationConnection] (https://github.com/CRMBuzz/CRMBuzzPowerTools/wiki/New-OrganizationConnection)
> 
> Add-User
> 
> Get-User
> 
> Get-UserAccessMembership

## Parameters ##
| Name  | Type | Description | Required? | Pipeline Input | Default Value |
| :-------------: | :-------------: | --------------- | --------:| --------: | :------: |
| OrganizationService  | OrganizationService  | Organization Service created when logging to the CRM Server (New-OrganizationConnection) | True | False | |
| DomainName  | String  | User Domain Name (AD) [MyDomain\ASaldana] | True | False | |
| EmailAddress | String | Email Address for the User (Will be used as the Primary Email Address) | True | False | |
| FirstName | String | User First Name | True | False | |
| LastName | String | User Last Name  | True | False | |
| Title | String | User Title information | True | False | |
| Version | String | CRM Version 2011, 2013, 2015  | True | False | 2011, 2013, 2015 |



## Returns ##
> Returns Guid ID as string
>
> Error Return a Null object

## Example 1 ##
> Demonstrate how to Add a User passing all values as string 

<pre>
Add-PSSnapin CRMBuzzPowerTools
[string]$connString = Get-Content "C:\POWERSHELL\FinalSCRIPTS\ConnectionString.txt" -Raw
$CRMConn = New-OrganizationConnection  -ConnectionString $connString -Verbose
Add-User -OrganizationService $CRMConn -DomainName "MyDOmain\ASaldana" -FirstName "Abe" -LastName "Saldana" -EmailAddress "ASaldana@MyDomain.com" -Title "Developer" -Version 2015 -Verbose
</pre>

## Example 2 ##
> Demonstrate how to Add a User using String Variables

<pre>
Add-PSSnapin CRMBuzzPowerTools
[string]$connString = Get-Content "C:\POWERSHELL\FinalSCRIPTS\ConnectionString.txt" -Raw
$CRMConn = New-OrganizationConnection  -ConnectionString $connString -Verbose
            [string]$Fname = "Abe"
            [string]$LName = "Saldana"
            [string]$DomainName = "MYDomain\Asaldana"
            [string]$EmailAddress = "AbeSaldana@MyDomain.com"
            [string]$Title = "Developer"
Add-User -OrganizationService $CRMConn -DomainName $DomainName -FirstName $Fname -LastName $LName -EmailAddress $EmailAddress -Title $Title -Version 2015 -Verbose</pre>

## Example 3 ##
> Demonstrate how to Add a User from a CSV file, and also Approving Email Address, Add Security Roles, Add Field Level Security Profiles and Teams.
> 
> Under the Scirpts folde use the script called "_**User_BulkAddAndAssigments_Template.ps1**_" the script will require the CSV file "_**CSV_User_BulkAddAndAssigments_Template.csv**_"
>
> Update the CSV with your Values and the Connection String File "_**ConnectionString.txt**_"
