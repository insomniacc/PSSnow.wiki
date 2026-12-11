Sends CIs (and their relations) through the Identification and Reconciliation engine, which matches existing CIs to avoid duplicates and only accepts data from authorized sources.  
`-Simulate` shows what would happen (insert/update) without committing anything.

```powershell
$Items = @(
    @{ className = "cmdb_ci_linux_server"; values = @{ name = "lnx01"; serial_number = "ABC123" } }
    @{ className = "cmdb_ci_app_server_tomcat"; values = @{ name = "tomcat@lnx01"; install_directory = "/opt/tomcat"; tcp_port = "8080" } }
)
$Relations = @( @{ parent = 1; child = 0; type = "Runs on::Runs" } )

(Invoke-SNOWIdentifyReconcile -DataSource "ServiceNow" -Items $Items -Relations $Relations -Simulate).items | Select-Object className, operation
Invoke-SNOWIdentifyReconcile -DataSource "ServiceNow" -Items $Items -Relations $Relations
```
The enhanced options (`-PartialPayloads`, `-PartialCommits`, `-DeduplicatePayloads`, `-GenerateSummary`) use the enhanced endpoint.
