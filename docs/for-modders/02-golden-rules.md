# The golden rules

*Six short rules that keep your mod working in single player, on hosted games and on dedicated servers.*

Follow these six rules and your FSCore integration will work everywhere: single player, a hosted game, and a 16-player dedicated server.

## 1. Always check before you call

FSCore may not be installed, and a server owner can switch any FSCore module off. Check every table before you use it:

```lua
local core = MyMod.fscore()
if core ~= nil and core.Economy ~= nil then
    -- safe to use core.Economy here
end
```

## 2. Plug in once, from update()

Mods load in any order. Register your items, store entries and menu entries from `update()` the first time the engine is there, and remember that you did it. See the [quick start](01-start.md). FSCore forgets everything when a map closes, so reset your "done" flags in `deleteMap()`.

## 3. Money, items and XP change on the SERVER

In multiplayer, wallets, backpacks and skills live on the server. Call `deposit`, `withdraw`, `addItem`, `removeItem` and `addXP` **on the server only**: `if g_server ~= nil then ... end`.

A player's own machine can't change them, it can only **ask**. You ask with a small event of your own. See [Multiplayer](14-integration.md).

> Single player and the host of a hosted game **are** the server, so `g_server ~= nil` is true there. That is why everything "works" in single player even when the multiplayer path is broken. Always test on a dedicated server too.

## 4. Register on every machine

Items, store entries, prompts, menu entries and chat commands are **local lists** on each machine. Register them on the server **and** on every player's machine. Running your registration code from `update()` everywhere does exactly that.

## 5. Start every id with your mod's name

`"lemonadestand_lemonade"`, not `"lemonade"`. Ids are shared with FSCore and every other mod. A clash means one of the two items silently doesn't load.

## 6. Keep callbacks short and nil-safe

When FSCore calls your function (an event, a prompt, a menu entry), an error in your code also stops FSCore's code. Check your inputs first, and return early:

```lua
core.subscribe("REPUTATION_LEVEL_UP", function(data)
    if data == nil or data.userId == nil then return end
    -- your code
end, MyMod)
```

GIANTS' ModHub does not accept `pcall`, so write guard-first code instead of wrapping it.

## Fair play

- **Real value only.** Pay players for real work or real sales, the way the base game does (a sale, a prize, a job). Don't make money appear from nothing: it ruins a server's economy.
- **Plug in, don't copy.** Use FSCore through its public functions. Copying FSCore's code or art into your mod isn't allowed.

## Bonus: user ids

Almost everywhere, FSCore identifies a player by their **unique user id** (a string):

```lua
local userId = core.Identity.getLocalUserId()                 -- this machine's player
local userId = core.AdminAuth.connectionUserId(connection)    -- the player who sent an event (server)
```

---

[All pages](README.md) · Also on [fscore.gg/modders/golden-rules](https://fscore.gg/modders/golden-rules/)
