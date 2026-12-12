# Players, licences and farm roles

*Read FSCore's player profiles, licences, farm roles and permissions, vehicle licences and server settings.*

FSCore knows a lot about each player: their name and profile, their licences, their role on the farm, and which vehicles they're allowed to drive. Your mod can **read** all of it.

## Who is this player?

```lua
local id = core.Identity
local me       = id.getLocalUserId()          -- this machine's player
local fullName = id.getFullName(userId)       -- "Jamie Fields" (their FSCore character name)
local profile  = id.getProfile(userId)        -- nil until they made their FSCore character
if profile ~= nil then
    -- profile.firstName, profile.lastName, profile.specialization, profile.farmId ...
end
```

## Licences

```lua
if core.Identity.hasLicense(userId, "cdl") then
    -- may drive big trucks
end
```

Licence ids: `standard_driver`, `cdl`, `ag_operator`, `veterinary`, `mechanical`, `forestry`, `commercial_transport`, `fire_rescue`, `fishing`, `marine`, `hazmat`, `forklift` (and `helicopter` from FSCore 1.1).

When the server has switched FSCore's player profiles (Identity) off, `hasLicense` always says yes. Your mod never blocks players for something the server doesn't use. If your own feature should follow the licence switch too, also check `core.Config.isRuleEnabled("enable_licenses")`.

## Vehicles: which licence, and may they drive it?

```lua
local vk = core.VehicleKeys
local needs = vk.getRequiredLicense(vehicle)       -- e.g. "cdl", or nil when no licence is needed
if vk.playerCanOperate(userId, vehicle) then
    -- licensed for this vehicle
end
```

## Farm roles and permissions

```lua
local fm = core.FarmManager
local role = fm.getRole(farmId, userId)            -- the player's role on that farm
if fm.hasPermission(farmId, userId, "sellVehicle") then
    -- allowed to sell the farm's vehicles
end
```

Permission keys: `buyVehicle`, `sellVehicle`, `buyPlaceable`, `sellPlaceable`, `manageContracts`, `manageContracting`, `tradeAnimals`, `createFields`, `landscaping`, `cutTrees`, `manageProductions`, `hireAssistant`, `resetVehicle`, `transferMoney`, `updateFarm`, `manageRights`.

## Hunger, thirst and fatigue (server)

```lua
local needs = core.Needs
needs.addThirst(userId, 20)     -- quench thirst by 20 (0-100)
needs.addHunger(userId, 15)
needs.addFatigue(userId, 10)    -- rest
```

Read needs on the server only: a player's machine doesn't have everyone's needs.

## Is a server setting on?

```lua
if core.Config.isRuleEnabled("enable_fishing") then
    -- this server uses FSCore fishing
end
```

Module switches are named `enable_<module>`: for example `enable_needs`, `enable_licenses`, `enable_reputation`, `enable_crafting`, `enable_phone`, `enable_radial`, `enable_slashcommands`, `enable_shops`, `enable_pets`, `enable_mining`.

---

[All pages](README.md) · Also on [fscore.gg/modders/players](https://fscore.gg/modders/players/)
