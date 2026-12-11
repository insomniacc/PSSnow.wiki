The Change Management API is change model and type aware (normal, emergency, standard), and covers approvals, CIs, conflicts and scheduling.  
`Get-SNOWChangeRequest` / `New-SNOWChangeRequest` etc. still query the change_request table directly.

```powershell
#Create changes (Get-SNOWChangeModel lists the available change models)
$Change = New-SNOWChange -Type Normal -Properties @{ short_description = "Upgrade database" } -PassThru
Get-SNOWChangeModel | Select-Object name, sys_id
New-SNOWChange -Model "Normal" -Properties @{ short_description = "Upgrade database" }
$Template = Get-SNOWStandardChangeTemplate -TextSearch "reboot" | Select-Object -First 1
New-SNOWChange -StandardTemplate $Template.sys_id -Properties @{ short_description = "Reboot lnx01" }

#Query and update
Get-SNOWChange -Type Emergency -Query "active=true"
Get-SNOWChange -Query "number=CHG0030001" | Set-SNOWChange -Properties @{ work_notes = "Updated" }
Get-SNOWChangeState -Sys_ID $Change.sys_id

#CIs, impacted services and risk
Add-SNOWChangeCI -Sys_ID $Change.sys_id -AssociationType Affected -CI "<ci sys_id>" -RefreshImpactedServices -Wait
Get-SNOWChangeCI -Sys_ID $Change.sys_id -AssociationType Impacted
Update-SNOWChangeImpactedService -Sys_ID $Change.sys_id -Wait
Update-SNOWChangeRisk -Sys_ID "<standard change sys_id>"    #standard changes only

#Conflicts and approvals
Start-SNOWChangeConflictCheck -Sys_ID $Change.sys_id
(Get-SNOWChangeConflict -Sys_ID $Change.sys_id).conflicts
Stop-SNOWChangeConflictCheck -Sys_ID $Change.sys_id      #cancels a running check
Set-SNOWChangeApproval -Sys_ID $Change.sys_id -State Rejected -Comments "Backout plan missing"

#Scheduling
Get-SNOWChangeSchedule -Sys_ID $Change.sys_id -Wait
Set-SNOWChangeSchedule -Sys_ID $Change.sys_id -DurationSeconds 7200 -Wait

#Removing changes and change tasks (requires change_manager or admin)
Remove-SNOWChangeTask -Sys_ID "<change_task sys_id>"
Remove-SNOWChange -Sys_ID $Change.sys_id
```

Fields are returned as values by default, use `-DisplayValue true` for display values or `-DisplayValue all` for both.  
CI association, scheduling and impacted service refreshes run asynchronously in ServiceNow, `-Wait` waits for the result (or pipe the returned worker into `Get-SNOWChangeWorker -Wait`).
