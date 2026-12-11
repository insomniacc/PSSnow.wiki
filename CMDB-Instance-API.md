The CMDB Instance API creates and updates CIs through identification and reconciliation, so duplicates are avoided and the discovery source is recorded.  
`-Source` must be a valid choice for the discovery_source field (e.g ServiceNow).

```powershell
#List CIs in a class
Get-SNOWCMDBInstance -ClassName "cmdb_ci_linux_server" -Query "nameSTARTSWITHlnx" -Limit 10

#Get a CI with its relations
Get-SNOWCMDBInstance -ClassName "cmdb_ci_linux_server" -Sys_ID "<sys_id>"

#Create / update
New-SNOWCMDBInstance -ClassName "cmdb_ci_linux_server" -Source "ServiceNow" -Attributes @{name = "lnx01"; ip_address = "10.0.0.1"} -PassThru
Set-SNOWCMDBInstance -ClassName "cmdb_ci_linux_server" -Sys_ID "<sys_id>" -Source "ServiceNow" -Attributes @{ram = "16384"}

#Relations
New-SNOWCMDBRelation -ClassName "cmdb_ci_linux_server" -Sys_ID "<sys_id>" -Source "ServiceNow" -OutboundRelations @{target = "<ci sys_id>"; type = "<cmdb_rel_type sys_id>"}
Remove-SNOWCMDBRelation -ClassName "cmdb_ci_linux_server" -Sys_ID "<sys_id>" -Relation_Sys_ID "<cmdb_rel_ci sys_id>"

#Class metadata (attributes, identification and relationship rules)
(Get-SNOWCMDBMeta -ClassName "cmdb_ci_linux_server").attributes | Select-Object element, label
```

`Set-SNOWCMDBInstance` updates only the attributes provided, use `-Replace` for a full update (PUT).
