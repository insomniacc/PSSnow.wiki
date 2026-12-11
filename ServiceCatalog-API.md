There are many benefits of creating a request via the service catalog API, rather than say, just creating a request via the table API.  
For one, if you do it via the table API, you would have to create the request, requested item, any tasks that should be generated, set all the properties, assignment group and so on.  
Creating the same type of request via the service catalog however, would be just like a user logging that request through the portal, any workflows in the background will trigger normally, request, requested items, tasks will all spawn automatically as they normally would do.  
  
In this example, I'm opening a whitelist ip firewall request.  
The `-sys_id` provided to `New-SNOWSCCartItem` can be obtained by navigating to the desired catalog form in your web browser and copying the sys_id from the URL.  

```powershell
New-SNOWSCCartItem -Sys_ID "e91336da4fff0200086eeed18110c7a3" -Properties @{
    primary_contact  = "a8f98bb0eb32010045e1a5115206fe3a"
    cost_center      = "a581ab703710200044e0bfc8bcbe5de8"
    ip_range         = "127.0.0.1"
    business_purpose = "testing"
} -Checkout -PassThru
```

Other examples to interact with the service catalog cart:

```powershell
#View the cart
Get-SNOWSCCart

#Checkout the cart
Invoke-SNOWSCCart -Checkout -PassThru

#Empty the cart
Invoke-SNOWSCCart -Empty

#Submit the cart (works with both one-step and two-step checkout)
Invoke-SNOWSCCart -SubmitOrder -PassThru

#Change the quantity of, or remove, an item in the cart
(Get-SNOWSCCart).items | Select-Object -First 1 | Set-SNOWSCCartItem -Quantity 2
(Get-SNOWSCCart).items | Select-Object -First 1 | Remove-SNOWSCCartItem
```

Catalogs, categories and items (including their variables) can be browsed, and items ordered directly without the cart:

```powershell
#Find an item and inspect its variables
$Item = Get-SNOWSCCatalogItem -Text "Standard Laptop" -Limit 1
(Get-SNOWSCCatalogItem -Sys_ID $Item.sys_id).variables | Select-Object name, label, mandatory

#Order it immediately
New-SNOWSCOrder -Sys_ID $Item.sys_id -Properties @{business_purpose = "New starter"} -PassThru

#Check who the item can be ordered on behalf of, and get a user's delivery address
(Get-SNOWSCInvalidDelegatedUser -Sys_ID $Item.sys_id -User "<user sys_id>","<user sys_id>").invalidUsers
Get-SNOWUser -user_name "bruce.wayne" | Get-SNOWSCDeliveryAddress
Test-SNOWSCItemDelegation -Sys_ID $Item.sys_id -User "62826bf03710200044e0bfc8bcbe5df1"

#Get the display value of a variable value, e.g the name of a referenced user
Get-SNOWSCVariableDisplayValue -Sys_ID "2a3947a10a0a020e007f12648f8790c0" -Value "62826bf03710200044e0bfc8bcbe5df1"

#Wishlist
New-SNOWSCWishlistItem -Sys_ID $Item.sys_id
Get-SNOWSCWishlist

#Submit a record producer (e.g create an incident)
Invoke-SNOWSCRecordProducer -Sys_ID "<record producer sys_id>" -Properties @{urgency = "2"; comments = "Printer offline"} -PassThru
```

Ordering from an order guide takes three steps. The guide's variables are submitted to find the items it selects, those items (all of them, with any mandatory variables) are added to the cart, then the cart is submitted:

```powershell
$Guide = "<order guide sys_id>"
$GuideItems = Get-SNOWSCOrderGuideItem -Sys_ID $Guide -Properties @{position = "developer"}
#Mandatory variables of each item
$GuideItems | Select-Object name, @{ n = 'mandatory'; e = { ($_.variables | Where-Object mandatory).name } }

$Items = $GuideItems | ForEach-Object {
    @{ sys_id = $_.sys_id; sysparm_quantity = 1; variables = @{} } #add each item's mandatory variables here
}
Invoke-SNOWSCOrderGuide -Sys_ID $Guide -Items $Items
Invoke-SNOWSCCart -SubmitOrder -PassThru
```

Things to know:
- Wishlists only work for catalogs with `enable_wish_list` set (Service Catalog > Catalogs), otherwise ServiceNow returns "Item cannot be added to Wish List".
- `Remove-SNOWSCCartItem` also removes wishlist items (they are cart items in a separate cart).
- ServiceNow blocks two variable sets on one item from sharing a variable name (the "Check for same name variables" business rule).
- `Get-SNOWSCCatalogItem -Type` only filters on `record_producer` and `order_guide`.
