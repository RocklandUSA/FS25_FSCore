# Example mod: Lemonade Stand

*A complete, working FSCore companion mod in about 250 lines - download it, play it, copy it.*

**Lemonade Stand** is a small, complete mod that plugs into **seven FSCore engines** at once. Download it, try it in game, then copy it as the start of your own mod.

**[Download FS25_FSCoreLemonadeStand.zip](https://fscore.gg/downloads/FS25_FSCoreLemonadeStand.zip)** · [Source on GitHub](../../examples/FS25_FSCoreLemonadeStand/) · **[Watch it built on YouTube](https://youtu.be/jOBdaf2AE3k)**

Free to copy and change, for any mod of your own.

## What it does in game

1. **Buy Lemonade** at any FSCore General Store ($4). It goes in your backpack.
2. Thirsty? **Drink it** from the backpack (+30 thirst).
3. Press **F9 > Items > Open a lemonade stand here**. A compass marker shows your stand.
4. Stand at it and press **R  Sell a lemonade ($8)**. You get **+$8 cash** and **+5 Business XP**, and the stand **texts your phone**.
5. 20 customers a day. The count resets every in-game morning.
6. Type **/lemonade** to see today's sales.
7. Without FSCore it does nothing, and causes no errors.

## The files

```text
FS25_FSCoreLemonadeStand/
  modDesc.xml                     the mod's name, icon and scripts
  icon_lemonadeStand.dds          made from the FSCore icon template (green ring)
  img/lemonade.dds                the backpack icon (256 x 256)
  scripts/LemonadeSellEvent.lua   the player's machine asks the server to sell
  scripts/LemonadeStand.lua       everything else
  LICENSE.md
```

## How it plugs in (LemonadeStand.lua)

| Step | FSCore engine | Guide page |
|---|---|---|
| A drinkable Lemonade item | `core.Inventory.registerItem` | [Backpack items](04-inventory.md) |
| Lemonade in the General Store | `core.Services.registerCatalogItem` | [Stores](05-store.md) |
| "Open a lemonade stand here" | `core.Radial:contribute` | [F9 radial menu](09-radial-menu.md) |
| "R  Sell a lemonade" + compass marker | `core.Interaction.registerPoint`, `core.Compass.addMarker` | [Walk-up prompts](08-interaction.md) |
| Pay the player | `core.Economy.deposit` | [Money](06-money.md) |
| Business XP | `core.Reputation.addXP` | [Skills & XP](07-skills.md) |
| A text from "Lemonade Stand" | `core.Phone.sendSystemText` | [Phone](10-phone.md) |
| Sales counts, saved and synced | `core.registerNamespace`, `core.get`, `core.set` | [Saved data](13-data-contract.md) |
| New customers every morning | `core.subscribe("DAY_CHANGED")` | [Events](12-events.md) |
| /lemonade | `core.SlashCommands.register` | [Chat commands](11-chat-commands.md) |
| Selling in multiplayer | your own event + `core.AdminAuth.connectionUserId` | [Multiplayer](14-integration.md) |

## The heart of it: plug in once

```lua
function LemonadeStand:update(dt)
    local core = LemonadeStand.fscore()
    if core == nil or core.isReady == nil or not core.isReady() then
        return   -- no FSCore (yet): do nothing
    end
    LemonadeStand.hookInto(core)   -- registers each engine the first time it is there
end
```

## The sale: always on the server

```lua
function LemonadeStand.serverSell(userId)
    if g_server == nil or userId == nil or userId == "" then return end
    local core = LemonadeStand.fscore()
    if core == nil or core.Inventory == nil or core.Economy == nil then return end

    if not core.Inventory.hasItem(userId, LemonadeStand.ITEM_ID, 1) then
        LemonadeStand.text(userId, "You're out of lemonade! Buy some at the General Store.")
        return
    end
    local removed = core.Inventory.removeItem(userId, LemonadeStand.ITEM_ID, 1)
    if removed == nil or removed.success ~= true then return end

    core.Economy.deposit(userId, LemonadeStand.SELL_PRICE, "cash", "Lemonade Stand sale")
    core.Reputation.addXP(userId, "business", LemonadeStand.XP_PER_SALE)
    LemonadeStand.text(userId, "Sold a lemonade! +$8 cash, +5 Business XP.")
end
```

The full file has comments on every step. Open it next to this guide.

## Make it yours

1. Rename the folder and zip: `FS25_YourModName`.
2. Search and replace `LemonadeStand` with your mod's name in both scripts, and `LemonadeSellEvent` with `YourModSellEvent`.
3. Change the item id (`lemonadestand_lemonade`), the namespace, the texts and the prices.
4. Make your own icon from the [FSCore icon template](18-branding.md).
5. Test single player, then a dedicated server with a friend.

> **Note:** the stand is a prompt plus a compass marker, not a 3D model. Adding a model (a placeable or a prop) is normal FS25 modding, and the prompt can sit right next to it.

---

[All pages](README.md) · Also on [fscore.gg/modders/examples](https://fscore.gg/modders/examples/)
