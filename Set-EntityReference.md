# Set-EntityReference #
> Create a new Entity Reference Object

## Syntax ##
`
Set-EntityReference [-EntityName] <string> [-EntityReferenceID] <string> [-ReferenceName] <string> [<CommonParameters>]
`


## Description ##
> PowerShell cmdlet to create a Entity Reference Object from individual string values


## Related Commands ##
> [Get-EntityReferenceByName](https://github.com/CRMBuzz/CRMBuzzPowerTools/wiki/Get-EntityReferenceByName)

## Parameters ##
| Name  | Type | Description | Required? | Pipeline Input | Default Value |
| :-------------: | :-------------: | --------------- | --------:| --------: | :------: |
| EntityName | String | Entity Name or EntityLogical.Name (lowercase) | True | False | |
| EntityReferenceID | String | Entity ID -Guid value as String | True | False | |
| ReferenceName | String | Reference Name or Details for the Reference | True | False | |



## Returns ##
> Returns an EntityReference object
>
> Error Return a new EntityReference Object

## Example 1 ##
> Demostration to generate an Entity reference variable, passing the string values

<pre>
$ContactReference = Set-EntityReference -EntityName "contact" -EntityReferenceID "fe2248d2-5409-e111-8cfe-005056be01e1" -ReferenceName "Abe Saldana"

Returns 

$ContactReference
Id                            LogicalName                   Name                          ExtensionData
--                            -----------                   ----                          -------------
fe2248d2-5409-e111-8cfe-00... contact                       Abe Saldana


</pre>


## Example 2##
>  Demostration to generate an Entity reference variable, using string variables

<pre>
[string]$EntityName = "contact"
[string]$EntityId = "fe2248d2-5409-e111-8cfe-005056be01e1"
[string]$ReferenceName = "Abe Saldana"

$ContactReference = Set-EntityReference -EntityName $EntityName -EntityReferenceID $EntityId -ReferenceName $ReferenceName

</pre>
