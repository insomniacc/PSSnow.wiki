The Batch API allows sending multiple requests but within the same call, reducing the overhead.  
All New-SNOW*, Set-SNOW* and Remove-SNOW* table commands in this module are supported.  
Set-SNOWUserPhoto, New-SNOWAttachment and New-SNOWImport are also supported.  
The scriptblock runs in your own scope (so local variables can be used), supported commands are batched and any other commands (e.g Get-SNOW*) run as normal.  

Lets say as an example, we want to update all user email addresses based on first and last names.  
In my test instance I have 621 users.  
We could use `Set-SNOWUser` in a loop, and I tried this, but gave up after waiting 43 seconds to only get to the 50th user.

Now lets introduce `Invoke-SNOWBatch`, we can take the same code, and just wrap it with this command:

```powershell
$Users = Get-SNOWUser

Invoke-SNOWBatch -Scriptblock {
    ForEach ($User in $Users){
        $User | Set-SNOWUser -Email "$($User.first_name).$($User.last_name)@CompanyEmail.com"
    }
} -Parallel
```
Timing the above took only 8 seconds and made only 5 calls to the API.  
(The default setting is 150 items per batch, however this can be adjusted with `-BatchSize`)

Failed requests within a batch (status 400 or above) are written as errors, and requests ServiceNow could not process in time (`unserviced_requests`) are resubmitted automatically (`-MaxRetries`, default 2).

Things to know:
- ServiceNow limits the output of one batch call to about 10MB. The request that crosses the limit fails with "Max output size reached" and the requests after it are resubmitted, so large responses (e.g attachments, or `-PassThru` on many records) are better sent in smaller batches with `-BatchSize`.

Note:  
`-parallel` uses a bundled [Invoke-Parallel](https://github.com/RamblingCookieMonster/PowerShell/blob/master/Invoke-Parallel.ps1) all credit on that goes to [RamblingCookieMonster](https://github.com/RamblingCookieMonster)
