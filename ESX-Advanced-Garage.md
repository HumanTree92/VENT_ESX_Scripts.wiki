* Saying you don’t own any Vehicles / Can’t Pull Vehicles out of Garage/Impound
  * If this pops up then you installed it wrong or you have edited the script. I don’t offer support if you edit anything besides the `config.lua`

***

## Setting up to Work with ESX Property
Go to `server/main.lua` of `esx_property` & do the following:
* Under - `TriggerClientEvent('esx_property:setPropertyOwned', xPlayer.source, name, true, rented)`
  * Add - `xPlayer.triggerEvent('esx_advancedgarage:getPropertiesC')`
* Under - `xPlayer.triggerEvent('esx_property:setPropertyOwned', name, false)`
  * Add - `xPlayer.triggerEvent('esx_advancedgarage:getPropertiesC')`

***
## Adding Categories
### Step 1: Go to `client/main.lua` & do the following:
* Under `elseif pJob == 'civ' and vType == 'cars' then`
  * Add - 
```lua
ESX.TriggerServerCallback('esx_advancedgarage:getOwnedVehicles', function(ownedVehicles)
	if #ownedVehicles > 0 then
		table.insert(elements, {label = _U('customcategory'), value = 'customcategory', spawnloc = this_Garage.Spawner, spawnhead = this_Garage.Heading})
	end
end, pJob, 'customcategory')
```
  * Change - `customcategory` to whatever the Category is.

### Step 2: Go to `locales/en.lua` & do the following:
* Under `['vans'] = 'Vans',`
  * Add - `['customcategory'] = 'customcategory',`
  * Change - `customcategory` to whatever the Category is.

### Step 3: Go to `server/main.lua` & do the following:

