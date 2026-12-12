# Multiplayer: ask the server

*The one pattern every FSCore mod needs: a player's machine asks, the server checks and does it.*

In multiplayer, a player's own machine **shows** things (prompts, menus, the backpack) but the **server** owns money, items, XP and saved data. So when a player presses R at your prompt or picks your F9 entry, their machine has to **ask the server**. You do that with a small **event** of your own.

FSCore's own events can't be used by other mods (each mod has its own), so you write one. It is short. This is the exact event from the [Lemonade Stand](17-examples.md):

## 1. The event (its own file: scripts/MySellEvent.lua)

```lua
MySellEvent = {}
local MySellEvent_mt = Class(MySellEvent, Event)
InitEventClass(MySellEvent, "MySellEvent")          -- the name must be unique: start it with your mod's name

function MySellEvent.emptyNew()
    return Event.new(MySellEvent_mt)
end

function MySellEvent.new()
    return MySellEvent.emptyNew()
end

function MySellEvent:writeStream(streamId, connection)
    -- send nothing: the server knows who sent it
end

function MySellEvent:readStream(streamId, connection)
    self:run(connection)
end

function MySellEvent:run(connection)
    if connection:getIsServer() then return end       -- only the server handles it
    local core = MyMod.fscore()
    if core == nil then return end
    local userId = core.AdminAuth.connectionUserId(connection)   -- WHO pressed the button
    MyMod.serverSell(userId)
end
```

List the event file **before** your main script in `modDesc.xml`:

```xml
<extraSourceFiles>
    <sourceFile filename="scripts/MySellEvent.lua"/>
    <sourceFile filename="scripts/MyMod.lua"/>
</extraSourceFiles>
```

## 2. Ask: from the prompt or menu (player's machine)

```lua
function MyMod.requestSale()
    if g_server ~= nil then
        -- single player or the host: we ARE the server
        MyMod.serverSell(MyMod.fscore().Identity.getLocalUserId())
    else
        g_client:getServerConnection():sendEvent(MySellEvent.new())
    end
end
```

## 3. Check and do it (server)

```lua
function MyMod.serverSell(userId)
    if g_server == nil or userId == nil then return end
    local core = MyMod.fscore()
    if core == nil or core.Inventory == nil or core.Economy == nil then return end
    if not core.Inventory.hasItem(userId, "mymod_lemonade", 1) then return end   -- check FIRST
    core.Inventory.removeItem(userId, "mymod_lemonade", 1)
    core.Economy.deposit(userId, 8, "cash", "Lemonade sale")
end
```

## Why it's built like this

- **The server decides who the player is**, from the connection. Never put a user id in the event and trust it: anyone could send any id.
- **The server checks everything again** (have they got the item? the money? the level?), even if the player's machine already checked.
- **Admin-only actions:** `core.AdminAuth.isConnectionAdmin(connection)` tells the server whether the sender is a server admin.

```lua
function MyAdminEvent:run(connection)
    if connection:getIsServer() then return end
    local core = MyMod.fscore()
    if core == nil or not core.AdminAuth.isConnectionAdmin(connection) then return end
    -- admin-only work here
end
```

## Test it properly

Single player and the host don't need events (they are the server), so a broken event only shows up for other players. **Always test on a dedicated server** with a second player, or have a friend join your hosted game.

## Mods FSCore already includes

FSCore includes a few features that also exist as standalone mods. When their standalone mod is installed, FSCore steps aside (Feed Ratio Lock) or takes over cleanly (Compass Heading Display). Making a feature FSCore already has? Talk to us first [on Discord](https://discord.gg/xd9B6uSEjV): we'd rather work together than have two versions fighting.

---

[All pages](README.md) · Also on [fscore.gg/modders/integration](https://fscore.gg/modders/integration/)
