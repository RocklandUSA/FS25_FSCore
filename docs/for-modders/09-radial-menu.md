# The F9 radial menu

*Add your mod's actions to FSCore's F9 radial menu - into a standard category or a wedge of your own.*

Players open FSCore's radial menu with **F9** (or the pad). It has five standard categories: **Vehicles, Clothing, Jobs, Items and Settings**. Your mod can add entries to any of them. Empty categories hide themselves.

## Add an entry

The radial menu only exists on **players' machines** (never on a dedicated server), and it appears one frame after the map loads. So check for it in `update()`:

```lua
local core = MyMod.fscore()
if core ~= nil and core.Radial ~= nil and not MyMod.hooked.radial then
    core.Radial:contribute("ITEMS", MyMod.MOD_NAME, {
        { label = "Whistle for the horse", action = function() MyMod.whistle() end },
        { label = "Check the weather vane", action = function() MyMod.showWind() end },
    })
    MyMod.hooked.radial = true
end
```

> **Use a colon:** `core.Radial:contribute(...)`, not `core.Radial.contribute(...)`. The radial menu is the one FSCore engine that uses colon calls.

- **Category:** `"VEHICLE"`, `"CLOTHING"`, `"JOBS"`, `"ITEMS"` or `"SETTINGS"`.
- **Provider id:** your mod's name. Contributing again with the same id replaces your entries.
- **`action`** runs on the player's own machine. To change money, items or XP, send your own event to the server. See [Multiplayer](14-integration.md).

## Entries that change

Pass a **function** instead of a list, and FSCore asks it again every time the menu opens:

```lua
core.Radial:contribute("ITEMS", MyMod.MOD_NAME, function()
    if MyMod.standOpen then
        return { { label = "Close my lemonade stand", action = MyMod.closeStand } }
    end
    return { { label = "Open a lemonade stand here", action = MyMod.openStand } }
end)
```

## Entry options

| Field | Meaning |
|---|---|
| `label` | the text on the wedge |
| `action` | `function()` run when picked |
| `submenu` | a list of more entries (instead of `action`) |
| `isVisible` | `function() return true/false end`: hide the entry |
| `isEnabled` | `function() return true/false end`: show it greyed out |
| `danger` | `true`: shown in red (for "Delete", "Reset" and similar) |
| `icon` | full path to a DDS icon (optional) |

## A wedge of your own

A big mod can have its own top-level wedge:

```lua
core.Radial:register("MYMOD", {
    label = "Ranch",
    order = 60,
    items = { { label = "Call the vet", action = MyMod.callVet } },
})
```

Use this sparingly: five standard categories keep the menu easy to use for everyone.

---

[All pages](README.md) · Also on [fscore.gg/modders/radial-menu](https://fscore.gg/modders/radial-menu/)
