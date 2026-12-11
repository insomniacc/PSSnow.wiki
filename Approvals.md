Approvals are records in the sysapproval_approver table. They are usually created by a flow or workflow, but approvers can be added, decisions changed and approvals removed directly:
```powershell
$RITM = Get-SNOWSCRequestedItem -number "RITM0010001"
$Approver = Get-SNOWUser -user_name "abel.tuter"

#Add an approver
$Approval = New-SNOWApprover -sysapproval $RITM.sys_id -approver $Approver.sys_id -source_table "sc_req_item" -state "requested" -PassThru

#List the approvals on the requested item
Get-SNOWApprover -sysapproval $RITM.sys_id -DisplayValue true | Select-Object approver, state

#Approve, reject or change a decision (comments are added to the approval's activity)
Set-SNOWApprover -Sys_ID $Approval.sys_id -state "approved" -comments "Budget confirmed"
Set-SNOWApprover -Sys_ID $Approval.sys_id -state "rejected" -comments "A spare laptop is available"

#Remove an approval
Remove-SNOWApprover -Sys_ID $Approval.sys_id
```

### Things to know
- The approver of an existing approval cannot be changed: ServiceNow ignores changes to `approver` and `sysapproval` after the approval is created, without an error. To reassign an approval, remove it and add a new one.
- Out of the box, ServiceNow only lets `approver` and `sysapproval` be set for a request, requested item, catalog task, change request or standard change proposal. For any other task (e.g an incident) the approval is created with both fields empty; `New-SNOWApprover -PassThru` writes a warning when that happens.
- `-sysapproval` is required by `New-SNOWApprover`. `document_id` cannot be set through the Table API (its write ACL needs the maint role).
- Adding or approving an approval does not change the task's own `approval` field or start its flow or workflow: whether the task moves on depends on how it is processed.
- For change requests, `Set-SNOWChangeApproval` (Change Management API) approves or rejects the change as the current user.
