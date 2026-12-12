# Events: react to what happens in FSCore

*Listen for new days, level-ups, players joining, items used and more.*

FSCore announces what happens through **events**. Your mod listens with `core.subscribe` and FSCore calls your function every time it happens.

## Listen

```lua
local core = MyMod.fscore()
if core ~= nil and g_server ~= nil and not MyMod.hooked.events then
    core.subscribe("DAY_CHANGED", function(data)
        MyMod.refillTheWell()
    end, MyMod)                 -- the last argument: "who is listening" (your mod's table)
    MyMod.hooked.events = true
end
```

Stop listening (for example in `deleteMap`) with `core.unsubscribeAll(MyMod)`. FSCore also forgets all listeners when the map closes, so subscribe again on every load (the `hooked` pattern does this for you).

## Events you can use

| Event | When | `data` | Where |
|---|---|---|---|
| `HOUR_CHANGED` | every in-game hour | `{}` | every machine |
| `DAY_CHANGED` | every new in-game day | `{}` | every machine |
| `PERIOD_CHANGED` | every new month (period) | `{}` | every machine |
| `PLAYER_JOINED` | a player joins | `{ uniqueUserId, farmId, connection }` | server |
| `PLAYER_LEFT` | a player leaves | `{ uniqueUserId }` | server |
| `PRE_SAVE` | just before the game saves | `{}` | server |
| `REPUTATION_XP_ADDED` | a player earned XP | `{ userId, skill, amount, newXp, newLevel }` | server |
| `REPUTATION_LEVEL_UP` | a player levelled up | `{ userId, skill, newLevel, title }` | server |
| `NEEDS_DEPLETED` | hunger/thirst/fatigue ran out | `{ userId, need }` | server |
| `NEEDS_RECOVERED` | a need is back up | `{ userId, need }` | server |
| `INVENTORY_ITEM_USED` | a player pressed Use on an item | `{ userId, itemId, qty }` | server |
| `MINIJOB_COMPLETED` | a Giggit gig was finished | details of the gig | server |
| `DATA_CHANGED:<namespace>` | your saved data changed | `{ namespace, key, value }` | server |

To react on **one** machine only (for example, to pay out once a day), subscribe inside `if g_server ~= nil then`.

## Keep listeners safe

FSCore calls listeners one after the other. **An error in yours stops the ones after it**, FSCore's own included. So:

```lua
core.subscribe("REPUTATION_LEVEL_UP", function(data)
    if data == nil or data.userId == nil then return end   -- check first
    -- short, simple work here
end, MyMod)
```

## Your own events

`core.publish("MYMOD_WELL_FULL", { coins = 100 })` lets other mods listen to **your** mod. Start the name with your mod's name.

---

[All pages](README.md) · Also on [fscore.gg/modders/events](https://fscore.gg/modders/events/)
