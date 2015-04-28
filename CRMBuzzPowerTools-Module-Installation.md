# Module Installation #

The framework was designed and developed for integration between CRM (Online/OnPrem) and PowerShell for scripting automation. Flexible framework and tool for administration and SDK pseudo code integration with Microsoft Dynamics CRM 2013/2015

The installation is the initial step, the following step by step details are focus on the Module installation, and will not contain the PSSnapin setup instructions. 

PSSnapin setup instructions will be included in another independent wiki article.

* From the BIN Folder download the file CRMBuzzPowerTools_Module_2_0_0_10_setup.zip
* Copy the file on the Documents folder or the `C:\Users\<logged User>\Documents` folder
* Un-package the zip file CRMBuzzPowerTools_Module_2_0_0_10_setup.zip under the same Documents folder
 * Final Assembly location `\Documents\WindowsPowerShell\Modules\CRMBuzzPowerTools\CRMBuzz.PowerTools.PSSnapin.dll `

* Open a PowerShell session 
* To Import the module use the following cmdlet:

`Import-Module $home\Documents\WindowsPowerShell\Modules\CRMBuzzPowerTools\CRMBuzz.PowerTools.PSSnapin.dll -Force -WarningAction SilentlyContinue -DisableNameChecking `

> Installing the files under the logged User Documents folder allow to enable the framework on your PowerShell sessions without having to register the assembly

To install the PSSnapin go to the Wiki Article ***[Registering the CRMBuzzPowerTools](http://www.crmbuzz.co/crmbuzzpowertoolsmoduleinstallation/)***

## Related Commands ##
> List all Modules Available on the PowerShell Session

` Get-Module -ListAvailable `

> List all Cmdlets for the PSSnapin

` Get-Command -PSSnapin CRMBuzz.PowerTools.PSSnapin `



