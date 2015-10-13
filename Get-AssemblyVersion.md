# Get-AssemblyVersion #
> Get the assembly version (PSSNapin) CRMBuzz.PowerTools.PSSnapin.dll current version 2.0.0.10/2.0.0.15

## Syntax ##
` 
Get-AssemblyVersion [<CommonParameters>]
`


## Description ##
> PowerShell cmdlet to show the assembly version, most current version is 2.0.0.15 last modifications on 10/13/2015
Previous version 2.0.0.10 last modifications on 4/29/2015

## Related Commands ##


## Parameters ##
| Name  | Type | Description | Required? | Pipeline Input | Default Value |
| :-------------: | :-------------: | --------------- | --------:| --------: | :------: |



## Returns ##
> Version number as string


## Example 1 ##
> Show Assembly version and display Title, Product Name, Copyright and Company

<pre>
Get-AssemblyVersion -Verbose
</pre>

<pre>
 VERBOSE: ==============================================================================
 VERBOSE: Title............: CRMBuzz.PowerTools.PSSnapin
 VERBOSE: ProductName......: CRMBuzz.PowerTools.PSSnapin
 VERBOSE: Copyright........: Abraham Saldana Copyright © AbeSaldana 2015
 VERBOSE: Company..........: Abraham Saldana
 VERBOSE: 
 VERBOSE: PSSnaping Version: 2.0.0.15
 VERBOSE: ==============================================================================
 2.0.0.15
 VERBOSE: 
 VERBOSE: 
</pre>