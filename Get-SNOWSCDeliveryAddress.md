## SYNOPSIS
Retrieves the delivery address for a user

## SYNTAX

```
Get-SNOWSCDeliveryAddress [-User] <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Returns the shipping address used by the service catalog for the specified user.

## EXAMPLES

### EXAMPLE 1
```powershell
Get-SNOWUser -user_name "bruce.wayne" | Get-SNOWSCDeliveryAddress
Returns the delivery address for the user
```

## PARAMETERS

### -User
The sys_id of the user

```yaml
Type: System.String
Parameter Sets: (All)
Aliases: SysID, Sys_ID

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ProgressAction
Determines how PowerShell responds to progress updates (common parameter).

```yaml
Type: System.Management.Automation.ActionPreference
Parameter Sets: (All)
Aliases: proga

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

PSCustomObject. The delivery address.
## NOTES

## RELATED LINKS

[Get-SNOWSCDeliveryAddress](Get-SNOWSCDeliveryAddress)

[https://docs.servicenow.com/csh?topicname=c_ServiceCatalogAPI.html&version=latest](https://docs.servicenow.com/csh?topicname=c_ServiceCatalogAPI.html&version=latest)
