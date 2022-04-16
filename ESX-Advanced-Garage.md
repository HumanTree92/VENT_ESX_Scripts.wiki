* Saying you don’t own any Vehicles / Can’t Pull Vehicles out of Garage/Impound
  * If this pops up then you installed it wrong or you have edited the script. I don’t offer support if you edit anything besides the `config.lua`

***

## Setting up to Work with ESX Property
Go to `server/main.lua` of `esx_property` & do the following:
* Under - `TriggerClientEvent('esx_property:setPropertyOwned', xPlayer.source, name, true, rented)`
  * Add - `xPlayer.triggerEvent('esx_advancedgarage:getPropertiesC')`
* Under - `xPlayer.triggerEvent('esx_property:setPropertyOwned', name, false)`
  * Add - `xPlayer.triggerEvent('esx_advancedgarage:getPropertiesC')`