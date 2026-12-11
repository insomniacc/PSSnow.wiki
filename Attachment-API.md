Please see the below example to upload an attachment, this can be applied to any table command that supports attachments:
```powershell
Get-SNOWUser -user_name "Bruce.Wayne" | New-SNOWAttachment -File "C:\temp\BatmanEnemies.csv"
```

Attachments can also be retrieved a simmilar way:
```powershell
Get-SNOWUser -user_name "Bruce.Wayne" | Get-SNOWAttachment -PassThru
```
Omitting `-PassThru` will return the attachment record, but not the attachment itself.  
While adding `-PassThru` will add the content into another property with the returned object.  
Text, JSON and XML attachments are returned as text, anything else (images, PDFs, archives etc.) as a byte array, which can be saved with `[System.IO.File]::WriteAllBytes()`.  

Alternatively if you wish to download the attachment directly to a file you can use the following:

```powershell
$User | Get-SNOWAttachment -OutputDestination "c:\super_secret_docs\" -Force
```
This will save the file into the destination folder with the original filename.   
Appending `-Force` will create the directory if it does not already exist.

If you wish to download the file and save with a different filename the following syntax can be used:
```powershell
$User | Get-SNOWAttachment -OutputDestination "c:\super_secret_docs\" -OutputFilename "Enemies.csv"
```

Uploading user photos is a similar process, however unlike regular attachments they are hidden.  
Due to this there's a separate function:

```powershell
$User | Set-SNOWUserPhoto -Filepath "C:\temp\Bruce.jpg"
```

Hidden attachments can still be seen using the `-DisregardSourceTable` parameter:

```powershell
$User | Get-SNOWAttachment -DisregardSourceTable | Remove-SNOWAttachment
```

Attachments can be renamed, and attributes (key value pairs such as alt text) added, updated and removed:

```powershell
$Attachment = Get-SNOWIncident -number "INC0010001" | Get-SNOWAttachment | Where-Object file_name -eq "image.png"
$Attachment | Rename-SNOWAttachment -NewName "network-diagram.png"
$Attachment | New-SNOWAttachmentAttribute -Key "alt_text" -Value "Network diagram of the London office"
$Attachment | Get-SNOWAttachmentAttribute | Set-SNOWAttachmentAttribute -Value "Network diagram of the Leeds office"
$Attachment | Remove-SNOWAttachmentAttribute -Key "alt_text"
```
