# ConvertTo-Guid #
> Convert a string to GUID object.

## Syntax ##
`
ConvertTo-Guid [[-ConvertToGuid] <string>] [<CommonParameters>]
`


## Description ##
> PowerShell cmdlet to convert a string value to a Guid object


## Related Commands ##
> [New-Guid] (https://github.com/CRMBuzz/CRMBuzzPowerTools/wiki/New-Guid)

## Parameters ##
| Name  | Type | Description | Required? | Pipeline Input | Default Value |
| :-------------: | :-------------: | --------------- | --------:| --------: | :------: |
| ConvertToGuid | String | String ID representation ("xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx") | True | False | |



## Returns ##
> Returns a GUID object
>
> Error Return ?

## Example 1 ##
> Demostration to Convert a string object to a Guid Object

<pre>

[Guid]$MyID = ConvertTo-Guid -ConvertoToGuid "64270b77-a771-e411-941e-00155dcfc00d"

</pre>

