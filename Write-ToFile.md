# Write-ToFile #
> Write to an external file, appending a string message.

## Syntax ##
`
Write-ToFile [-FileLocation] <string> [-Message] <string> [<CommonParameters>]
`


## Description ##
> PowerShell cmdlet to permanently trace and save information in external local physical file, you can use this functionality to trace or log messages inside your powershell script
>
> If file do not exist, a new file will be created.

## Related Commands ##
> 

## Parameters ##
| Name  | Type | Description | Required? | Pipeline Input | Default Value |
| :-------------: | :-------------: | --------------- | --------:| --------: | :------: |
| FleLocation | String | File Name and Path  | True | False | |
| Message | String | Message body appended in the file | True | False | |


## Returns ##
> Returns nothing
>
> 

## Example 1 ##
> Demonstration to log information on an external file

<pre>

Write-ToFile -FileLocation c:\temp\TraceFile.txt -Message "This is my initial message" -Verbose

</pre>
