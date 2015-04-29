# Set-OptionSetValue #
> Converta numeric value to a OptionSet Object

## Syntax ##
`
Set-OptionSetValue [-Value] <int> [<CommonParameters>]
`


## Description ##
> PowerShell cmdlet to convert am integer value to an OptionSet Object


## Related Commands ##


## Parameters ##
| Name  | Type | Description | Required? | Pipeline Input | Default Value |
| :-------------: | :-------------: | --------------- | --------:| --------: | :------: |
| Value | Integer | Integer value that represent the option number | True | False | |



## Returns ##
> Returns an OptionSet object
>
> Error Return ?

## Example 1 ##
> Demostration to Convert a integer object to an OptionSet Object

<pre>

$targetValue = Set-OptionSetValue -Value 166110000 

$targetValue.GetType()
IsPublic IsSerial Name                                     BaseType
-------- -------- ----                                     --------
True     False    OptionSetValue                           System.Object

</pre>
