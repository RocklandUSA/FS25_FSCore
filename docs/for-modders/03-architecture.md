# How FSCore fits together

*One public API, about thirty engines, and what happens when a server switches a module off.*

## One entry point

Everything public lives on **`g_currentMission.FSCore`** (we call it `core` in every example). FSCore sets it while the map loads, and it stays until the map closes.

```lua
local core = g_currentMission.FSCore
core.isReady()       -- true once FSCore has started
core.getVersion()    -- "1.0.0.4" today, "1.1.0.0" from January
core.isServer()      -- true on the server, in single player and for the host
```

## The engines you can plug into

| Engine | Where | What your mod can do |
|---|---|---|
| Backpack | `core.Inventory` | Add your own items, drinks and food; give, take and check items |
| Stores | `core.Services` | Sell your items in the General Store, Farm Supply and fuel stations |
| Money | `core.Economy` | Pay players, charge them, check balances (cash, bank, farm) |
| Skills & XP | `core.Reputation` | Give XP in 9 skills, check levels, lock things behind a level |
| Hunger & thirst | `core.Needs` | Feed and refresh players, read their needs |
| Walk-up prompts | `core.Interaction` | "R  Do something" prompts anywhere in the world |
| F9 radial menu | `core.Radial` | Your own entries in the F9 menu |
| Phone | `core.Phone` | Texts and notifications on the FSCore phone |
| Chat commands | `core.SlashCommands` | Your own `/commands` |
| Compass | `core.Compass` | Markers on FSCore's compass bar |
| Events | `core.subscribe` | React to new days, level-ups, players joining and more |
| Saved data | `core.get` / `core.set` | Save your own data in FSCore's save, synced to every player |
| Players | `core.Identity` | Names, profiles and licences |
| Farm roles | `core.FarmManager` | Owner / manager / worker, farm permissions |
| Vehicle keys | `core.VehicleKeys` | Licence needed for a vehicle, locked or not |
| Server settings | `core.Config` | Is a rule or module switched on? |

Map makers don't need Lua at all: see [For map makers](16-map-makers.md).

## When modules are switched off

Server owners can switch FSCore's modules on and off in **FSCore Server Settings**. Your mod must cope with that:

- Most engines **stay available and answer safely** when switched off. Inventory, Economy, Reputation, Needs, Phone, Interaction, Services and Identity behave like this: an empty list, `false`, or "everyone is allowed".
- A few only exist while their module is on: **Crafting, Bulletin board, Giggit (MiniJobs), Time Clock (Employment), Dealership, Garage, Farm Garage, Vehicle Rentals, Clothing, Salvaging and Real Estate.** When their module is off, the table is `nil`. That's one more reason for golden rule 1: always check first.
- To ask directly:

```lua
if core.Config ~= nil and core.Config.isRuleEnabled("enable_needs") then
    -- hunger and thirst are on for this server
end
```

## When things appear

| Machine | Engines are ready |
|---|---|
| Single player / host | while the map loads |
| Player joining a server | a few seconds after joining, once the server has sent its settings |
| F9 radial menu | on the first frame after loading (players only, never on a dedicated server) |

The safe pattern from the [quick start](01-start.md) handles all of this: check in `update()` and plug in once.

---

[All pages](README.md) · Also on [fscore.gg/modders/architecture](https://fscore.gg/modders/architecture/)
