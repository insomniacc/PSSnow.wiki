For deployment pipelines (Azure DevOps, GitHub Actions, Jenkins etc.). Requires the sn_cicd.sys_ci_automation or admin role, and the CICD REST API plugin (com.glide.continuousdelivery) for update sets.
Operations run asynchronously in ServiceNow and return a progress id, pipe the response into `Get-SNOWCICDProgress -Wait` to wait for them to finish. Failed operations are written as errors.

```powershell
#Applications from the application repository
Publish-SNOWCICDApp -Scope "x_acme_app" -Version "1.0.3" -DevNotes "Approval fixes" | Get-SNOWCICDProgress -Wait
$Install = Install-SNOWCICDApp -Scope "x_acme_app" -Version "1.0.3"
$Install | Get-SNOWCICDProgress -Wait
Undo-SNOWCICDApp -Scope "x_acme_app" -Version $Install.rollback_version

#Batch install applications and plugins
$Batch = Install-SNOWCICDBatch -Name "Release 42" -Package @(
    @{ id = "90eb8d3a1b1e1010e2ad6283cc4bcbd5"; type = "application"; requested_version = "1.0.3" }
    @{ id = "com.glide.continuousdelivery"; type = "plugin" }
)
$Batch | Get-SNOWCICDProgress -Wait | Get-SNOWCICDBatchResult
$Batch | Undo-SNOWCICDBatch

#Plugins
Enable-SNOWCICDPlugin -ID "com.servicenow_now_calendar" | Get-SNOWCICDProgress -Wait

#Source control
$GitCredential = (Get-SNOWObject -Table basic_auth_credentials -Query "name=GitHub acme" -Fields sys_id).sys_id #Git username and personal access token, with read and write access
Import-SNOWCICDApp -RepoUrl "https://github.com/acme/x_acme_app.git" -Branch "main" -CredentialSysID $GitCredential | Get-SNOWCICDProgress -Wait
Sync-SNOWCICDSourceControl -Scope "x_acme_app" -Branch "release/1.1" | Get-SNOWCICDProgress -Wait

#Automated tests, failing the pipeline if any tests fail
$Results = Start-SNOWCICDTestSuite -Name "Smoke tests" | Get-SNOWCICDProgress -Wait -TimeoutSeconds 1800 | Get-SNOWCICDTestSuiteResult
if($Results.rolledup_test_failure_count -gt 0){ throw "$($Results.rolledup_test_failure_count) tests failed" }

#Instance scans (scans use -InstanceScan to track progress)
Start-SNOWCICDInstanceScan -Full | Get-SNOWCICDProgress -InstanceScan -Wait -TimeoutSeconds 3600

#Update sets: create, retrieve from another instance, preview, commit and back out (see Moving update sets between instances below)
New-SNOWCICDUpdateSet -Name "CHG0040007 - Approvals" -Scope "global"
Receive-SNOWCICDUpdateSet -Sys_ID "73dd24e39dcd1e10f877036c70ae59ae" -SourceSysID "4bc2a2a59d811e10f877036c70ae59c5" | Get-SNOWCICDProgress -Wait
Test-SNOWCICDUpdateSet -Sys_ID "4ee89999c9e19e10f877184664aecd42" | Get-SNOWCICDProgress -Wait
Install-SNOWCICDUpdateSet -Sys_ID "4ee89999c9e19e10f877184664aecd42" | Get-SNOWCICDProgress -Wait
Undo-SNOWCICDUpdateSet -Sys_ID "73dd24e39dcd1e10f877036c70ae59ae"
```

Rollbacks and back outs ask for confirmation, use `-Confirm:$false` in unattended pipelines.

Things to know:
- Running automated tests through the API needs the `sn_atf.schedule.enabled` system property, and ServiceNow only accepts it once `sn_atf.runner.enabled` is true, so set that one first.
- `Install-SNOWCICDApp` also installs ServiceNow Store applications, not only applications from the company's application repository.
- The first install of an application cannot be rolled back with `Undo-SNOWCICDApp`, only an upgrade (use the `rollback_version` returned by the install).
- A full instance scan takes longer than the 600 second default of `Get-SNOWCICDProgress -TimeoutSeconds`.

## Moving update sets between instances
Promotes customisations from one instance to another (for example dev → test → prod) without exporting and importing XML by hand. It does the same as the **Retrieved Update Sets** page in ServiceNow, so it can run unattended in a release pipeline, with the preview acting as a gate before anything is committed.

The commands run against the **target** instance (the one receiving the changes), which pulls the update set from the **source**. PSSnow holds one connection at a time, so use `Set-SNOWAuth` to switch between them.

Requirements
- The CICD REST API plugin (com.glide.continuousdelivery) on the target, and the sn_cicd.sys_ci_automation (or admin) role for the account PSSnow uses on the target.
- An admin account on the source, saved on the target in an update source record (`sys_update_set_source`). ServiceNow uses it to read the update set from the source.
- The update set must be **Complete** on the source.

### 1. Register the source instance (once)
```powershell
Set-SNOWAuth -Instance "acmetest" -ClientID $env:PSSNOW_CLIENT_ID -ClientSecret (Get-Secret -Name PSSnowTestSecret)

#The password is an encrypted field, so it has to be sent with -InputDisplayValue
$Source = New-SNOWObject -Table sys_update_set_source -InputDisplayValue -PassThru -Properties @{
    name     = "Dev"
    url      = "https://acmedev.service-now.com"
    username = "svc_updateset"
    password = (Get-Secret -Name AcmeDevUpdateSet -AsPlainText)
    type     = "dev"
    active   = "true"
}
#ServiceNow checks the connection when the record is saved, instance_id is filled in when it succeeds
$Source.instance_id

#Later runs can look it up instead
$Source = Get-SNOWObject -Table sys_update_set_source -Query "name=Dev" -Fields sys_id,instance_id
```

### 2. Find the update set on the source and mark it complete
```powershell
Set-SNOWAuth -Instance "acmedev" -ClientID $env:PSSNOW_CLIENT_ID -ClientSecret (Get-Secret -Name PSSnowDevSecret)
$UpdateSet = Get-SNOWObject -Table sys_update_set -Query "name=CHG0040007 - Approvals" -Fields sys_id,name,state
Set-SNOWObject -Table sys_update_set -Sys_ID $UpdateSet.sys_id -Properties @{ state = "complete" }
```
This step is often done by the developer when they finish the work.

### 3. Retrieve, preview and commit on the target
Each step returns a CI/CD progress object. The result of a retrieve includes `remote_update_set_id` (the retrieved copy) and the result of a commit includes `local_update_set_id` (the committed update set), so they can be piped straight into the next command.
```powershell
Set-SNOWAuth -Instance "acmetest" -ClientID $env:PSSNOW_CLIENT_ID -ClientSecret (Get-Secret -Name PSSnowTestSecret)

#-CleanupRetrieved replaces a copy retrieved earlier (e.g after more changes on the source)
$Retrieved = Receive-SNOWCICDUpdateSet -Sys_ID $UpdateSet.sys_id -SourceSysID $Source.sys_id -CleanupRetrieved | Get-SNOWCICDProgress -Wait

#Preview. A preview with problems is reported as an error
$Preview = $Retrieved | Test-SNOWCICDUpdateSet | Get-SNOWCICDProgress -Wait -ErrorAction SilentlyContinue
if($Preview.status -ne "2"){
    Get-SNOWObject -Table sys_update_preview_problem -Query "remote_update_set=$($Retrieved.remote_update_set_id)^statusISEMPTY" -Fields type,description,missing_item
    throw "Preview problems found: $($Preview.status_message)"
}

#Commit
$Commit = $Retrieved | Install-SNOWCICDUpdateSet | Get-SNOWCICDProgress -Wait
$Commit.local_update_set_id
```
`-SourceInstanceID $Source.instance_id` can be used instead of `-SourceSysID`, and `Receive-SNOWCICDUpdateSet -AutoPreview` previews as part of the retrieve.

To commit several update sets in one operation, in the order given:
```powershell
Install-SNOWCICDUpdateSet -Sys_ID $Retrieved1.remote_update_set_id, $Retrieved2.remote_update_set_id | Get-SNOWCICDProgress -Wait
```

### Preview problems
A typical problem is a collision, "Found a local update that is newer than this one", when a record was changed on the target after the version being imported was made. While a problem is open, a commit is refused with *409 The remote update set has unresolved preview problems*. There are two ways forward:
- Resolve each problem in ServiceNow (**Accept remote update** or **Skip remote update** on the update set's preview problems), then run the commit again. These actions cannot be done through the Table API, changing the problem's `status` field has no effect.
- Commit anyway with `Install-SNOWCICDUpdateSet -Force`. Every update in the update set is applied, **overwriting** the newer changes on the target, so only use it when the source should win.

### Backing out
```powershell
$Commit | Undo-SNOWCICDUpdateSet -Confirm:$false | Get-SNOWCICDProgress -Wait
```
Back out update sets in the reverse order they were committed. A back out fails with "Found 1 problem. Fix the problem and try the back out process again" if a record it would restore has been changed on the target since the commit, resolve that in ServiceNow on the local update set. `-KeepInstalls` keeps any batch installs that were made when the update set was committed.
