# Cheat sheet: every public function

*One page with every FSCore function companion mods can use, where it runs, and a link to its guide.*

`core` = `g_currentMission.FSCore`. **Where:** *any* = any machine, *server* = only on the server (single player and the host count as the server), *every* = register on every machine.

## Core

| Function | Where | What |
|---|---|---|
| `core.isReady()` | any | FSCore has started |
| `core.getVersion()` | any | `"1.0.0.4"` |
| `core.isServer()` | any | this machine is the server |
| `core.getCurrentFarmId()` | any | this player's farm id |
| `core.registerNamespace(ns, schema, defaults)` | every | your own saved data ([Saved data](13-data-contract.md)) |
| `core.get(ns, key, farmId?)` | any | read saved data |
| `core.set(ns, key, value, farmId?)` | server | write saved data (sent to all players) |
| `core.delete(ns, key, farmId?)` | server | delete a key |
| `core.subscribe(event, fn, owner)` | any | listen to an event ([Events](12-events.md)) |
| `core.unsubscribeAll(owner)` | any | stop listening |
| `core.publish(event, data)` | any | send your own event |
| `core.AdminAuth.connectionUserId(connection)` | server | who sent your event ([Multiplayer](14-integration.md)) |
| `core.AdminAuth.isConnectionAdmin(connection)` | server | is the sender an admin |

## Backpack: `core.Inventory` ([guide](04-inventory.md))

| Function | Where |
|---|---|
| `registerItem(itemId, config)` | every |
| `addItem(userId, itemId, qty)` → `{ success, added, reason }` | server |
| `removeItem(userId, itemId, qty)` → `{ success, removed, reason }` | server |
| `hasItem(userId, itemId, qty)` → true/false | server |
| `getItemDef(itemId)` | any |

## Stores: `core.Services` ([guide](05-store.md))

| Function | Where |
|---|---|
| `registerCatalogItem(storeType, entry)` | every |

## Money: `core.Economy` ([guide](06-money.md))

| Function | Where |
|---|---|
| `isAvailable()` | any |
| `deposit(userId, amount, account, reason)` | server |
| `withdraw(userId, amount, account, reason)` | server |
| `getBalance(userId, account)` | any |
| `canAffordFrom(userId, amount, account)` → ok, balance | any |

Accounts: `"cash"`, `"personal"`, `"farm"`.

## Skills & XP: `core.Reputation` ([guide](07-skills.md))

| Function | Where |
|---|---|
| `addXP(userId, skill, amount)` / `flush()` | server |
| `getLevel(userId, skill)` / `getXP(userId, skill)` / `getTitle(userId, skill)` | any |
| `hasMinLevel(userId, skill, level)` | any |
| `getSkillIds()` | any |

## Walk-up prompts: `core.Interaction` ([guide](08-interaction.md))

| Function | Where |
|---|---|
| `registerPoint({ id, modId, x, y, z, radius, prompt, callback })` | every player |
| `setPrompt(id, text)` / `setPointActive(id, on)` | every player |
| `unregisterPoint(id)` / `unregisterAllForMod(modId)` | every player |

## Compass: `core.Compass`

| Function | Where |
|---|---|
| `addMarker(id, { x, z, label, style })` / `removeMarker(id)` | player |

## F9 menu: `core.Radial` (colon calls!) ([guide](09-radial-menu.md))

| Function | Where |
|---|---|
| `core.Radial:contribute(category, providerId, itemsOrFunction)` | player |
| `core.Radial:removeContribution(category, providerId)` | player |
| `core.Radial:register(id, { label, order, items })` | player |

## Phone: `core.Phone` ([guide](10-phone.md))

| Function | Where |
|---|---|
| `sendSystemText("fsc_sys_<yourmod>", senderName, userId, text)` | server |
| `sendNotification(title, body, appId?, userId?)` | any |

## Chat commands: `core.SlashCommands` ([guide](11-chat-commands.md))

| Function | Where |
|---|---|
| `register({ name, description, phase, handler, aliases })` | every |

## Players: `core.Identity`, `core.FarmManager`, `core.VehicleKeys`, `core.Needs`, `core.Config` ([guide](15-players.md))

| Function | Where |
|---|---|
| `Identity.getLocalUserId()` | player |
| `Identity.getFullName(userId)` / `getProfile(userId)` | any |
| `Identity.hasLicense(userId, licenceId)` | any |
| `FarmManager.getRole(farmId, userId)` / `hasPermission(farmId, userId, key)` | any |
| `VehicleKeys.getRequiredLicense(vehicle)` / `playerCanOperate(userId, vehicle)` | any |
| `Needs.addHunger / addThirst / addFatigue(userId, amount)` | server |
| `Config.isRuleEnabled(ruleId)` | any |

## Not for companion mods

Anything not on this page, and anything starting with `_`, is FSCore's own internals. It can change in any update. If you need something that isn't here, **ask us [on Discord](https://discord.gg/xd9B6uSEjV)**: if it's useful, we'll make it public.

---

[All pages](README.md) · Also on [fscore.gg/modders/api](https://fscore.gg/modders/api/)
