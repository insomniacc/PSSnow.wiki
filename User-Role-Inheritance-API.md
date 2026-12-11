Requires the user_admin role.

```powershell
#Roles granted directly or through other roles (from_role) and through groups (from_group)
Get-SNOWUser -user_name "bruce.wayne" | Get-SNOWUserRoleInheritance
```
