# Saved data

*Save your mod's data inside FSCore's save file - kept with the savegame and sent to every player.*

FSCore has its own save file in every savegame. Your mod can keep its data there too, in a **namespace** of your own. FSCore saves it with the game and **sends it to every player** automatically.

## 1. Register your namespace (every machine, once)

```lua
local core = MyMod.fscore()
if core ~= nil and not MyMod.hooked.data then
    core.registerNamespace("mymod", {}, { coins = 0, lastWish = "" })   -- name, schema, default values
    MyMod.hooked.data = true
end
```

Name it after your mod. Two mods with the same namespace would overwrite each other.

## 2. Write (server)

```lua
if g_server ~= nil then
    core.set("mymod", "coins", 120)
    core.set("mymod", "lastWish", "A red tractor")
end
```

Values can be numbers, text, true/false or tables. Each `set` is sent to all players straight away.

## 3. Read (any machine)

```lua
local coins = core.get("mymod", "coins") or 0     -- always add "or <default>": nil until the first write
```

## Per-farm data

Add a farm id as the last argument, and each farm gets its own copy:

```lua
core.set("mymod", "coins", 50, farmId)
local coins = core.get("mymod", "coins", farmId) or 0
```

## Rules

- **Write on the server only.** A player's machine may ask to write, but the server refuses writes from normal players to a mod's namespace. Send your own event instead. See [Multiplayer](14-integration.md).
- Keep it small: settings, counters and short lists. Don't save big tables every frame. Write when something changes.
- Listen for changes with the `DATA_CHANGED:mymod` event (see [Events](12-events.md)).

---

[All pages](README.md) · Also on [fscore.gg/modders/data-contract](https://fscore.gg/modders/data-contract/)
