# Get-EntityReferenceByName #
> Create a new Entity Reference Object searching the Entity when you don't have the Id for the reference

## Syntax ##
`
 Get-EntityReferenceByName [[-OrganizationService] <OrganizationService>] [-EntityName] <string> [-FindFieldName] <string> [-ReferenceValue] <string> [<CommonParameters>]
`


## Description ##
> PowerShell cmdlet to create a Entity Reference Object searching the entity using a field and value, this will return the EntityReference from the Server connection


## Related Commands ##
> [Set-EntityReference](https://github.com/CRMBuzz/CRMBuzzPowerTools/wiki/Set-EntityReference)

## Parameters ##
| Name  | Type | Description | Required? | Pipeline Input | Default Value |
| :-------------: | :-------------: | --------------- | --------:| --------: | :------: |
| OrganizationService  | OrganizationService  | Organization Service created when logging to the CRM Server (New-OrganizationConnection) | True | False | |
| EntityName | String | Entity Name or EntityLogical.Name (lowercase) | True | False | |
| FindFieldName | String | Searching on this field for the Entity Reference | True | False | |
| ReferenceValue | String | Reference Value to base the search on that field | True | False | |



## Returns ##
> Returns an EntityReference object
>
> Error Return a new EntityReference Object

## Example 1 ##
> Demostration to generate an Entity reference variable, passing the string values

<pre>
Add-PSSnapin CRMBuzzPowerTools
[string]$connString = Get-Content "C:\POWERSHELL\FinalSCRIPTS\ConnectionString.txt" -Raw
$CRMConn = New-OrganizationConnection  -ConnectionString $connString -Verbose

$ContactReference2 = Get-EntityReferenceByName -OrganizationService $CRMConn -EntityName "contact" -FindFieldName "emailaddress1" -ReferenceValue "someone_b@example.com" -Verbose
VERBOSE: Searching for EntityReference
VERBOSE: EntityReference Retrieved: Entity: contact ID: 9d70cbdf-d3d2-e411-80f9-c4346bac9940 Name:
VERBOSE: Done...

$ContactReference2
Returns 

Id                            LogicalName                   Name                          ExtensionData
--                            -----------                   ----                          -------------
9d70cbdf-d3d2-e411-80f9-c4... contact

</pre>


## Example 2##
>  Demostration to generate an Entity reference variable, using string variables

<pre>
[string]$EntityName = "contact"
[string]$FieldName = "emailaddress1"
[string]$ReferenceValue = "someone_b@example.com"

$ContactReference2 = Get-EntityReferenceByName -OrganizationService $CRMConn -EntityName $EntityName -FindFieldName $FindFieldName -ReferenceValue $ReferenceValue -Verbose

</pre>
