# Sell in FSCore stores

*Put your items on the shelves of every General Store, Farm Supply and fuel station - with optional skill or custom locks.*

Once your item is in the backpack ([Backpack items](04-inventory.md)), one call puts it in FSCore's stores. FSCore takes the money, checks the backpack has room and hands the item over.

## Put an item on the shelf

Run this on **every machine** (so every player's store screen lists it), once, from `update()`:

```lua
local core = MyMod.fscore()
if core ~= nil and core.Services ~= nil and not MyMod.hooked.store then
    core.Services.registerCatalogItem("general_store", {
        itemId   = "mymod_apple_juice",   -- an item you registered with core.Inventory.registerItem
        label    = "Apple Juice",
        price    = 6,                     -- per bundle
        qty      = 1,                     -- items per bundle (qty = 3 sells packs of three)
        category = "consumables",
    })
    MyMod.hooked.store = true
end
```

**Store types:**

| `storeType` | Where |
|---|---|
| `"general_store"` | every General Store (and vending machines) |
| `"farm_supply"` | Farm Supply stores |
| `"fuel_station"` | fuel station shops |

Keep an item off the vending machines with `noVending = true`.

## Lock it behind a skill level

Players see the item greyed out with the skill and level they need, and FSCore refuses the sale before any money moves:

```lua
core.Services.registerCatalogItem("farm_supply", {
    itemId   = "mymod_golden_shears",
    label    = "Golden Shears",
    price    = 250,
    qty      = 1,
    minSkill = "husbandry",   -- one of the 9 skills (see Skills & XP)
    minLevel = 5,
})
```

## Your own lock

`canBuy` runs on the player's machine to grey the item out **and** on the server before the sale. Return `nil` to allow the sale, or a short sentence saying why not:

```lua
canBuy = function(userId)
    local id = core.Identity
    if id ~= nil and not id.hasLicense(userId, "ag_operator") then
        return "You need an Agricultural Operator licence for this."
    end
    return nil
end,
```

The store shows **Locked** on the item, and your sentence when the player tries to buy it. Keep `canBuy` fast and nil-safe: it runs every time the store screen redraws.

## Deliver it your own way

Not a backpack item, like a pallet, a vehicle or a service? Give the entry a `deliver` function. FSCore calls it on the server, and only charges the player when you return `success = true`:

```lua
deliver = function(userId, store, bundles, cost)
    -- spawn your pallet next to the store here ...
    return { success = true }
    -- or: return { success = false, reason = "The loading bay is full." }
end,
```

---

[All pages](README.md) · Also on [fscore.gg/modders/store](https://fscore.gg/modders/store/)
