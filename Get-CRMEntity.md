# Get-CRMEntity #
> Create a new Entity Object.

## Syntax ##
`
 Get-CrmEntity [-EntityName] <string> [[-ObjectType] <string>] [<CommonParameters>]
`


## Description ##
> PowerShell cmdlet to create a Entity Object, core entities you can use the ObjectType Early as Early Binding, any other entity (Custom or non core entities) use ObjectType Late as Late Binding

>
> For Early Binding Entity you can use the "." notation  for get the values or update the values on the Entity
>
>List of Entities


| EntityName | EntityName | EntityName | EntityName |
| :-----------------: | :-----------------: | :-----------------: | :-----------------: |
| account | accountleads | activitymimeattachment | activityparty |
| activitypointer | annotation | annualfiscalcalendar | appointment |
| asyncoperation | attributemap | audit | bulkdeletefailure |
| bulkdeleteoperation | bulkoperation | bulkoperationlog | businessunit |
| businessunitnewsarticle | calendar | calendarrule | campaign |
| campaignactivity | campaignactivityitem | campaignitem | campaignresponse |
| columnmapping | competitor | competitorproduct | competitorsalesliterature |
| connection | connectionrole | connectionroleassociation | connectionroleobjecttypecode |
| constraintbasedgroup | contact | contactinvoices | contactleads |
| contactorders | contactquotes | contract | contractdetail |
| contracttemplate | customeraddress | customeropportunityrole | customerrelationship |
| dependency | discount | discounttype | displaystring |
| duplicaterecord | duplicaterule | duplicaterulecondition | email |
| equipment | fax | goal | incident |
| incidentresolution | invoice | invoicedetail | isvconfig |
| kbarticle | kbarticlecomment | kbarticletemplate | lead |
| leadaddress | leadcompetitors | leadproduct | letter |
| license | list | listmember | opportunity |
| opportunityclose | opportunitycompetitors | opportunityproduct | orderclose |
| organization | phonecall | post | postcomment |
| postfollow | pricelevel | product | productassociation |
| productpricelevel | productsalesliterature | productsubstitute | publisher |
| publisheraddress | quarterlyfiscalcalendar | queue | queueitem |
| quote | quoteclose | quotedetail | role |
| roleprivilege | roletemplateprivileges | salesorder | salesorderdetail |
| semiannualfiscalcalendar | service | serviceappointment | servicecontractcontacts |
| subject | systemuser | task | team|
| teammembership | teamprofiles | template | territory |


> For Late Binding Entity you will need to use the "Attributes" array attribute to get or update the values on the Entity (Example 2)


## Related Commands ##
> Create-Record
> Update-Record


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



## Example 1##
>  Demostration hot to create an early binding entity and update the values

<pre>

 $MyAccount = Get-CrmEntity -EntityName "account" -ObjectType Early
 $MyAccount.EmailAddress1 = "Test@Test.com"

</pre>



## Example 2 ##
> Demonstrate how to create a late binding entity and update the values

<pre>
$MyContact = Get-CrmEntity -EntityName "contact" -ObjectType Late
$MyContact.Id = "9d70cbdf-d3d2-e411-80f9-c4346bac9999"
$MyContact.Attrbutes["EmailAddress1"] = "Test@Test.com"

returns


LogicalName     : contact
Id              : 9d70cbdf-d3d2-e411-80f9-c4346bac9999
Attributes      : {[EmailAddress1, Test@Test.com]}
EntityState     :
FormattedValues : {}
RelatedEntities : {}
ExtensionData   :



</pre>