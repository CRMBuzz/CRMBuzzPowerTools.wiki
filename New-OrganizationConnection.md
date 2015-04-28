# New-OrganizationConnection #
> Create A CRM organization connection

## Syntax ##
`
New-OrganizationConnection -ConnectionString <String>  [<CommonParameters>] 
`


## Description ##
> PowerShell command to make a CRM organization connection and keep it open for use with other cmdlets, uses the Microsoft.Xrm.Client.CrmConnection object to create the connection 

> Connection String format:
` "URL=http://abedemotrial2015.crm.dynamics.com, UserName=abe@abedemotrial2015.onmicrosoft.com, Password=Password, Timeout=00:45:00" 
`

## Related Commands ##
> This cmdlet is the basis for all other CRM connections

## Parameters ##
| Name  | Type | Description | Required? | Pipeline Input | Default Value |
| ------------- | ------------- | --------------- | --------| -------- | ------ |
| ConnectionString  | String  | Connection information URL, UserName, Password, TimeOut | True | False | |



## Returns ##
> Returns an OrganizationService object
>
> Error Return a Null object

## Example 1 ##
> Demonstrate how to do the connection string using a string value
<pre>
Add-PSSnapin CRMBuzzPowerTools
$CRMConn = New-OrganizationConnection -ConnectionString "Url=https://abe2013DEV.crm.dynamics.com; Username=user@Abe2013DEV.onmicrosoft.com; password=Password; Timeout=00:45:00"
</pre>

## Example 2 ##
> Demonstrate how to create a CRM organization connection using a string variable
<pre>
Add-PSSnapin CRMBuzzPowerTools
[string]$connString = "Url=https://abe2013DEV.crm.dynamics.com; Username=user@Abe2013DEV.onmicrosoft.com; password=Password; Timeout=00:45:00"

$CRMConn = New-OrganizationConnection -ConnectionString $connString  -Verbose
</pre>

## Example 3 ##
> Demonstrate how to create a CRM organization connection using a external file that have the connection string
<pre>
Add-PSSnapin CRMBuzzPowerTools
[string]$connString = Get-Content "C:\POWERSHELL\FinalSCRIPTS\ConnectionString.txt" -Raw
$CRMConn = New-OrganizationConnection  -ConnectionString $connString -Verbose
</pre>