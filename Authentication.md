PSSnow supports three ways to authenticate. In order of preference:

| Method | Recommended for | Notes |
|---|---|---|
| [OAuth client credentials](#oauth-client-credentials-recommended) | Scripts, scheduled tasks and pipelines | **Recommended.** No user password is sent or stored, tokens are short lived and renewed automatically |
| [OAuth password grant](#oauth-password-grant-legacy) | Existing integrations not yet migrated | Legacy. Deprecated by OAuth 2.1 and can be disabled on the instance |
| [Basic](#basic-authentication-not-recommended) | Quick tests on a personal developer instance only | Not recommended. ServiceNow is restricting inbound basic authentication |

Whichever method is used, the account needs the roles (and any ACLs) for the APIs and tables it works with, see [Roles for an integration user](#roles-for-an-integration-user).  
Please see [REST API security](https://docs.servicenow.com/csh?topicname=c_RESTAPI.html&version=latest) for more information.

## OAuth client credentials (recommended)
The client credentials grant is the ServiceNow recommended method for system to system integrations. The OAuth application authenticates as itself and runs as the user set on the application (the *OAuth Application User*), so no user password is involved.

```powershell
$ClientSecret = Read-Host -Prompt "Client secret" -AsSecureString
Set-SNOWAuth -Instance "InstanceName" -ClientID "<client id>" -ClientSecret $ClientSecret
```

An access token is requested straight away (so a misconfiguration fails at `Set-SNOWAuth`), kept in memory for the session and renewed automatically before it expires.

### Setting up the instance
Requires the `admin` (or `oauth_admin`) role. Available from the Washington DC release.

1. Create a dedicated integration user with only the roles it needs (see [Roles for an integration user](#roles-for-an-integration-user)). Tick *Web service access only* so the account cannot log in to the UI.
2. Enable the client credentials grant for inbound OAuth: create (or set) the system property `glide.oauth.inbound.client.credential.grant_type.enabled` with type `true | false` and value `true`. It is `false` by default.
3. Create the OAuth application. On Zurich and later use *System OAuth > Inbound Integrations > New integration > OAuth - Client credentials grant*, on earlier releases *System OAuth > Application Registry > Create an OAuth API endpoint for external clients*.
4. Set the *OAuth Application User* on the application to the integration user (on earlier releases you may need to add the field to the form).
5. Copy the client id and client secret.

## OAuth password grant (legacy)
The resource owner password credentials (ROPC) grant sends a username and password to get a token. OAuth 2.1 deprecates it, and ServiceNow's instance security hardening recommends turning it off with `glide.oauth.inbound.ropc.grant_type.disabled`. Use client credentials for new integrations.

```powershell
$Credential = Get-Credential
$ClientSecret = Read-Host -Prompt "Client secret" -AsSecureString
Set-SNOWAuth -Instance "InstanceName" -Credential $Credential -ClientID "<client id>" -ClientSecret $ClientSecret
```
Once the access token expires the refresh token is used to get a new one. If the refresh token has also expired, a new token is requested with the original credentials, so long running sessions do not need `Set-SNOWAuth` to be run again.  
On Zurich and later the OAuth application must allow the *Resource Owner Password Credentials* grant type.

## Basic authentication (not recommended)
Basic authentication sends the username and password with every request. ServiceNow is restricting inbound basic authentication (it can be blocked by the instance's REST API access policies), so only use it for quick tests against a personal developer instance.

```powershell
Set-SNOWAuth -Instance "InstanceName" -Credential (Get-Credential)
```

## Instance names and custom domains
`-Instance` accepts an instance name (`dev123456`), a host name or a URL, so instances on custom domains or other ServiceNow domains are supported:

```powershell
Set-SNOWAuth -Instance "itsm.company.com" -ClientID $ClientID -ClientSecret $ClientSecret
Set-SNOWAuth -Instance "https://acme.servicenowservices.com" -ClientID $ClientID -ClientSecret $ClientSecret
```

## Keeping secrets out of scripts
Do not put passwords or client secrets in scripts or source control. Store them in a vault and read them at run time, for example with [Microsoft.PowerShell.SecretManagement](https://learn.microsoft.com/powershell/utility-modules/secretmanagement/overview):

```powershell
#One off: Set-Secret -Name PSSnowClientSecret -Secret (Read-Host -AsSecureString)
Set-SNOWAuth -Instance "InstanceName" -ClientID $env:PSSNOW_CLIENT_ID -ClientSecret (Get-Secret -Name PSSnowClientSecret)
```
In CI/CD pipelines use the platform's secret store (e.g GitHub Actions secrets or Azure Key Vault) and convert the secret with `ConvertTo-SecureString -AsPlainText -Force` at run time.  
Grant the integration user the least privilege it needs, rotate the client secret regularly, and keep access token lifetimes short.

> ❕ Access token lifetimes should be no less than 5 minutes (by default they are 30 minutes). A token is renewed when it is within 3 minutes of expiring, to allow for long running calls.

## Roles for an integration user
Give the integration user only the roles for the APIs it uses. These were confirmed against a Zurich/Brazil personal developer instance:

| Commands | Role(s) |
|---|---|
| Table API reads and writes for incidents, problems, changes and tasks | `itil` |
| Users, groups and group members (`*-SNOWUser*`, `*-SNOWUserGroup*`), `Get-SNOWUserRoleInheritance` | `user_admin` |
| Service Catalog API (`*-SNOWSC*` cart, order, record producer, catalog lookups) | `catalog` (default for all users), `itil` for the requested item tables |
| Change Management API (`*-SNOWChange*`) | `sn_change_read` (read only), `itil` (create and update), `change_manager` (to approve) |
| CMDB Instance and CMDB Meta APIs (`*-SNOWCMDBInstance`, `*-SNOWCMDBRelation`, `Get-SNOWCMDBMeta`) | `itil` (`asset` alone is refused) |
| Identification and Reconciliation API (`Invoke-SNOWIdentifyReconcile`) | `itil` or `asset` |
| Import Set API (`New-SNOWImport`, `Get-SNOWImport`) | `import_transformer` |
| CI/CD API (`*-SNOWCICD*`) | `sn_cicd.sys_ci_automation` |
| Attachment API | The read/write access of the record the attachment is on |
| Email API (`Send-SNOWEmail`) | `email_api_send` |

Some operations need `admin` (or a custom ACL) on a default instance, even with the roles above:
- Deleting incidents and change tasks (`Remove-SNOWObject`, `Remove-SNOWChangeTask`) and changes through the Change Management API (`Remove-SNOWChange`)
- Creating generic `task` records (`New-SNOWTask`) and creating `sc_request`, `sc_req_item` and `sc_task` records directly with the Table API (order through the Service Catalog API instead)
- Updating RITM variables (`Set-SNOWRITMVariable`, the `sc_item_option` table, and `sc_multi_row_question_answer` for multi-row variable sets) and replacing a user photo (`Set-SNOWUserPhoto` deletes the existing photo)
- Sending email with `Send-SNOWEmail` (the `email_api_send` role alone was not enough on Zurich/Brazil)
- Creating update sets (`New-SNOWCICDUpdateSet`), and `Get-SNOWSCDeliveryAddress`

## Rate Limit Handling
By default rate limiting is not handled.  
Standard ServiceNow policies have limits applied on an hourly basis (not rolling).  
If a rate limit is hit, an error will be thrown to state that this has happened, the rule number for the policy violation, and the time until the rate limit will reset.  
  
If you wish for the module to automatically handle these (e.g wait until the reset and then retry the command), please use ```-HandleRateLimiting``` on the Set-SNOWAuth command, but please be aware this could cause the command to 'hang' for up to 60 minutes depending on which policy has been triggered.  

## Retries and errors
Transient failures (502, 503, 504) are retried automatically with a backoff (2, 4, 8 seconds).  
Timeouts and connection failures are also retried, except for POST requests, as the record may already have been created.  
The number of retries can be set with `-MaxRetries` on Set-SNOWAuth (default 3, 0 disables retries).

Errors include the message returned by ServiceNow, e.g `... ServiceNow: Operation Failed (ACL Exception Update Failed due to security constraints)`.  
Errors are non-terminating, so a failure for one record does not stop the rest of the pipeline, and nothing is returned for the failed record. Use `-ErrorAction Stop` (or try/catch with it) to stop on the first error. Each failed request adds one record to `-ErrorVariable`, reported against the command you called (e.g `SNOWWebRequestFailed,Set-SNOWUser`).

```powershell
try{
    $Users | Set-SNOWUser -active $false -ErrorAction Stop
}catch{
    Write-Warning "Stopped: $($_.Exception.Message)"
}
```

## Proxy Authentication
By default, the module will attempt to detect if there is a proxy being used for the instance (honouring any bypass list) and it will apply default credentials if none are supplied.  
Credentials can alternativly be provided to Set-SNOWAuth with the ```-ProxyCredential``` parameter.  
Or to bypass detection and provide a specific proxy address ```-ProxyURI``` can also be used.  

### Bypassing a proxy
There is also a ```-BypassDefaultProxy``` parameter which will ignore any system configured proxy.

> ⚠️ **This parameter is only available to PoweShell Core users**

### Bypassing a proxy on 5.1
Because the above switch is only available to Core users, you will need to apply the bypass to the machine config.  
This can be done in several places.  

For example on windows, Under 'Network & Internet \ Proxy'
We can add the bypass when modifying the proxy settings as shown below:  
![proxy_bypass](https://raw.githubusercontent.com/insomniacc/PSSnow/main/docs/images/ProxyBypass.png)

Alternatively (and depending on how your proxy is configured) you can also use system environment variables as per this [MS article](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient.defaultproxy?view=net-5.0)  
Please note using this method, it may be case sensitive.  
If in doubt, use lower case for the env variable names e.g 'no_proxy'.  
You will need to reboot for these settings to take effect.
