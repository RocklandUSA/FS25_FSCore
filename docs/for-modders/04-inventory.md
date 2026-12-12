# Backpack items, food and drinks

*Add your own items to FSCore's backpack, make them eat- or drinkable, and give, take or check them.*

FSCore gives every player a backpack with slots and a weight limit. Your mod can add new items to it.

## Add an item

Run this on **every machine** (server and players), once, from `update()`:

```lua
local core = MyMod.fscore()
if core ~= nil and core.Inventory ~= nil and not MyMod.hooked.item then
    core.Inventory.registerItem("mymod_horseshoe", {
        label       = "Lucky Horseshoe",
        description = "Found in the old barn. Collectors pay well for it.",
        weight      = 0.5,              -- kg
        stackable   = true,
        maxStack    = 5,
        sellPrice   = 40,               -- what FSCore's traders offer for one (0 = not sellable)
        icon        = MyMod.MOD_DIR .. "img/horseshoe.dds",   -- ALWAYS a full path
        modId       = MyMod.MOD_NAME,
    })
    MyMod.hooked.item = true
end
```

- **`icon` must be a full path.** Start it with `g_currentModDirectory` (we keep a copy in `MyMod.MOD_DIR`). A short path like `"img/horseshoe.dds"` is looked up inside FSCore's own folder and shows no icon.
- Icons are **256 x 256 DDS** (DXT5 with transparency). For the look, match FSCore's flat, outlined icon style. FSCore's own items are a good reference.
- `registerItem` returns `false` if the id is already taken. Start your ids with your mod's name.

## Make it a drink or food

Three extra fields, and players can eat or drink it from the backpack. A progress meter appears, and their hunger and thirst go up:

```lua
core.Inventory.registerItem("mymod_apple_juice", {
    label         = "Apple Juice",
    category      = "food",            -- "food" + useable + effect = eat/drink from the backpack
    useable       = true,
    effect        = { thirst = 30 },   -- hunger, thirst and/or fatigue, 0-100 (FSCore's water bottle = 35)
    shelfLifeDays = 3,                 -- optional: goes stale after 3 in-game days
    weight        = 0.3,
    stackable     = true,
    maxStack      = 10,
    icon          = MyMod.MOD_DIR .. "img/apple_juice.dds",
    modId         = MyMod.MOD_NAME,
})
```

## Give, take and check (server)

```lua
if g_server ~= nil then
    local result = core.Inventory.addItem(userId, "mymod_horseshoe", 1)
    -- result = { success = true/false, added = 1, reason = "..." }  (a full backpack = success false)

    if core.Inventory.hasItem(userId, "mymod_horseshoe", 1) then
        core.Inventory.removeItem(userId, "mymod_horseshoe", 1)
    end
end
```

FSCore updates the player's backpack on their screen by itself.

## Your own "Use" action

When a player presses **Use** (U) on an item that is not food or drink, FSCore sends an event. Catch it on the server:

```lua
core.subscribe("INVENTORY_ITEM_USED", function(data)
    if data == nil or data.itemId ~= "mymod_horseshoe" then return end
    -- data.userId used one: do your thing, then remove it yourself if it is used up
    core.Inventory.removeItem(data.userId, "mymod_horseshoe", 1)
end, MyMod)
```

## Next

Sell your item in FSCore's stores: [Stores](05-store.md).

---

[All pages](README.md) · Also on [fscore.gg/modders/inventory](https://fscore.gg/modders/inventory/)
