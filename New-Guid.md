# New-Guid #
> Returns a  new Guid ID or Convert a string to GUID object.

## Syntax ##
`
New-Guid [[-NewGuidValue] <string>] [<CommonParameters>]
`


## Description ##
> PowerShell cmdlet return a New Guid Id or Convert a string to a Guid Object


## Related Commands ##
> [Convert-Guid] (https://github.com/CRMBuzz/CRMBuzzPowerTools/wiki/ConvertTo-Guid)

## Parameters ##
| Name  | Type | Description | Required? | Pipeline Input | Default Value |
| :-------------: | :-------------: | --------------- | --------:| --------: | :------: |
| NewGuidValue | String | String ID representation ("xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx") | False | False | |



## Returns ##
> Returns a GUID object
>
> Error Return ?

## Example 1 ##
> Demostration to return a new Guid Id, no parameters need it

<pre>

$MID = New-Guid 

$MID

Guid
----
3e5095b1-f9c2-4890-8e8d-b7207dca8835
</pre>



## Example 2 ##
> Demostration to Convert a string object to a Guid Object

<pre>

$MyID = New-Guid -NewGuidValue "64270b77-a771-e411-941e-00155dcfc00d"
</pre>
