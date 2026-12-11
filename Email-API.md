Requires the email_api_send role.

```powershell
Send-SNOWEmail -To "bruce.wayne@example.com" -Subject "Maintenance tonight" -Body "Servers will be patched at 22:00"

#Associate the email with a record so it shows in the activity stream
Get-SNOWIncident -number "INC0010001" | Send-SNOWEmail -To "user@example.com" -Subject "Update" -Body "<b>Resolved</b>" -BodyAsHtml -PassThru | Get-SNOWEmail
```
