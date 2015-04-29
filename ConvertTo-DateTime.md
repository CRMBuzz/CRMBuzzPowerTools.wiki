# ConvertTo-DateTime #
> Convert a string to Date Time object.

## Syntax ##
`
ConvertTo-DateTime [-StringDateTime] <string> [<CommonParameters>]
`


## Description ##
> PowerShell cmdlet to convert a string value to a Date Time object


## Related Commands ##
> ConvertTo-Guid

## Parameters ##
| Name  | Type | Description | Required? | Pipeline Input | Default Value |
| :-------------: | :-------------: | --------------- | --------:| --------: | :------: |
| StringDateTime | String | String Date Time representation ("01/01/2014 14:02:02") | True | False | |



## Returns ##
> Returns a DateTime object
>
> Error Return ?

## Example 1 ##
> Demostration to Convert a string object to a DateTime Object

<pre>

[DateTime]$MyDate = ConvertTo-DateTime -StringDateTime "01/01/2014 13:00:01"

</pre>

