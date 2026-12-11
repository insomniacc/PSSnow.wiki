> Please note, to use Get-SNOWRITMVariableSet you will need read access to the following tables:  
> sc_req_item, sc_item_option_mtom, sc_item_option, sc_item_option_new  
> It is possible to make a call without the correct permissions; specific fields may be omitted from the response and there may not be any errors.

You may use the service catalog quite a lot, the questions and values filled out by users on a catalog form are saved into separate tables from the RITM itself.  
As such there's a separate command to make retrieval of these variables much easier.  
This command will get all the variables associated to a single RITM.

```powershell
$RITM = Get-SNOWRITM -number RITM0010001
$RITM | Get-SNOWRITMVariableSet
OR
Get-SNOWRITMVariableSet -number RITM0010001
```

You can also set RITM variables in a similar manor:

```powershell
$RITM | Set-SNOWRITMVariable -Name "business_purpose" -Value "Test Value"
```

Multi-row variable sets can be included with `-IncludeMultiRow`, each is returned as an array of row objects:

```powershell
(Get-SNOWRITMVariableSet -number RITM0010001 -IncludeMultiRow).server_list | Format-Table
```

Variable names are not unique across variable sets, if a name is repeated the duplicates are returned with a suffix (e.g `requested_for_2`).

A multi-row variable set is set by its internal name, `-Value` takes all of its rows and replaces the existing rows. Rows can be hashtables, the row objects returned by `-IncludeMultiRow` or a JSON array:

```powershell
#Change one row, keeping the others
$Rows = (Get-SNOWRITMVariableSet -number RITM0010001 -IncludeMultiRow).server_list
$Rows[0].ip = "10.0.0.5"
Set-SNOWRITMVariable -Number RITM0010001 -Name "server_list" -Value $Rows

#Replace all rows
Set-SNOWRITMVariable -Number RITM0010001 -Name "server_list" -Value @(
    @{ server = "lnx01"; ip = "10.0.0.1" }
    @{ server = "lnx02"; ip = "10.0.0.2" }
)
Set-SNOWRITMVariable -Number RITM0010001 -Name "server_list" -Value '[{"server":"lnx01","ip":"10.0.0.1"}]'

#Remove all rows
Set-SNOWRITMVariable -Number RITM0010001 -Name "server_list" -Value @()
```

- The columns of a multi-row variable set cannot be set on their own (e.g `-Name ip`), this writes an error. Set the whole variable set instead.
- Columns left out of a row are saved as empty. A column name that is not in the variable set writes an error and nothing is changed.
- The new rows are added before the existing rows are removed, so if adding a row fails the existing rows are kept.
- Values are saved as text, as the catalog saves them: reference columns take a sys_id, checkboxes take `true` or `false`.

Please see function get-help examples for more.
