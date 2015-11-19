# Get-ActivityParty #
> Create and return an ActivityParty Object. 

## Syntax ##
`
 Get-ActivityParty [-PartyReference] <EntityReference> [[-ActivityReference] <EntityReference>] [[-EmailAddressUsed] <string>] [[-ActivityParticipationTypeMask] <string> {Sender | ToRecipient | CCRecipient | BccRecipient | RequiredAttendee | OptionalAttendee | Organizer | Regarding | Owner | Resource | Customer | Partner}]  [<CommonParameters>]

`


## Description ##
> PowerShell cmdlet to create and return an Activity Party Object. An Activity party represents a person or group associated with an activity. An Activity can have multiple activity parties.


## Related Commands ##
> 
> 


## Parameters ##
| Name  | Type | Description | Required? | Pipeline Input | Default Value |
| :-------------: | :-------------: | --------------- | --------:| --------: | :------: |
| PartyReference | EntityReference | Party Reference | True | False | |
| ActivityReference | EntityReference | Activity Reference | True | False | |
| EmailAddressUsed | String | Email Address Used | True | False | |
| ActivityParticipationTypeMask | String | Activity Participation Type Mask | True | False | |


ActivityParticipationTypeMask Values

| Activity Party Type | Value | Description |
| :------------- | :-------------: | :--------------------------------- |
| Sender| 1 | Specifies the sender |
| ToRecipient | 2 | Specifies the recipient in the To field. |
| CCRecipient | 3 | Specifies the recipient in the Cc field. |
| BccRecipient | 4 | Specifies the recipient in the Bcc field. |
| RequiredAttendee | 5 | Specifies a required attendee. |
| OptionalAttendee | 6 | Specifies an optional attendee.|
| Organizer | 7 | Specifies the activity organizer.|
| Regarding | 8 | Specifies the regarding item. |
| Owner | 9 | Specifies the activity owner. |
| Resource | 10 | Specifies a resource. |
| Customer | 11 | Specifies a customer. |
| Partner | 12 | Specifies a partner |



The following table lists the activity party types that are supported for each activity, and the corresponding activity properties to specify those activity party types.

| Activity entity name | Supported activity Party type | Activity Attribute |
| :------------- | :-------------------------- | :--------------------------------- |
| Appointment | OptionalAttendee| Appointment.OptionalAttendees |
| | Organizer |Appointment.Organizer |
| | RequiredAttendee | Appointment.RequiredAttendees |
| CampaignActivity | Partner | CampaignActivity.Partners |
| | Sender | CampaignActivity.From |
| CampaignResponse | Customer | CampaignResponse.Customer |
| | Partner | CampaignResponse.Partner |
| | From | CampaignResponse.From |
| Email | BccRecepient | Email.Bcc |
| | CcRecepient | Email.Cc |
| | Sender | Email.Sender |
| | ToRecepient | Email.To |
| Fax | Sender | Fax.To|
| | ToRecepient | Fax.To |
| Letter | BccRecepient | Letter.Bcc |
| | Sender | Letter.Sender |
| | ToRecepient | Letter.To |
| PhoneCall | Sender | PhoneCall.From |
| | ToRecepient | PhoneCall.To |
| RecurringAppointmentMaster | OptionalAttendee | RecurringAppointmentMaster.OptionalAttendees |
| | Organizer | RecurringAppointmentMaster.Organizer |
| | RequiredAttendee | RecurringAppointmentMaster.RequiredAttendee |
| ServiceAppointment | Customer | ServiceAppointment.Customers |
| | Resource | ServiceAppointment.Resource |



## Returns ##
> Returns an ActivityParty object
>
> Error Return a new ActivityParty Object



## Example 1##
>  Demostration hot to create an Activity Party Object

<pre>



</pre>



