# Create for FSCore - Guide for Modders

Plug your Farming Simulator 25 mod into FSCore's backpack, stores, money, skills, phone, F9 menu and more, with a few lines of Lua. Simple steps, real examples, and your mod stays yours. **The more mods are FSCore Compatible, the bigger the FSCore world gets for everyone.**

Also on the website: **[fscore.gg/modders](https://fscore.gg/modders/)**

**Watch the video (3 min):** we build the Lemonade Stand example mod step by step - backpack item, store shelf, F9 menu, walk-up prompt, server sale and phone text.

[![Make Your Mod FSCore Compatible - watch on YouTube](https://img.youtube.com/vi/jOBdaf2AE3k/maxresdefault.jpg)](https://youtu.be/jOBdaf2AE3k)

**New here?** Read [Quick start](01-start.md), then download the [Lemonade Stand example mod](../../examples/FS25_FSCoreLemonadeStand/): a complete, working FSCore companion mod with comments on every step.

**Your icon:** use the [FSCore Compatible icon templates](18-branding.md): the FSCore logo in the corner and a ring colour for your mod's category.

## Start here

- **[Quick start: your first FSCore-compatible mod](01-start.md)**: Ten minutes from an empty folder to a mod that talks to FSCore - and still works without it.
- **[The golden rules](02-golden-rules.md)**: Six short rules that keep your mod working in single player, on hosted games and on dedicated servers.
- **[How FSCore fits together](03-architecture.md)**: One public API, about thirty engines, and what happens when a server switches a module off.

## Engines

- **[Backpack items, food and drinks](04-inventory.md)**: Add your own items to FSCore's backpack, make them eat- or drinkable, and give, take or check them.
- **[Sell in FSCore stores](05-store.md)**: Put your items on the shelves of every General Store, Farm Supply and fuel station - with optional skill or custom locks.
- **[Money: pay and charge players](06-money.md)**: Use FSCore's wallets: cash in the pocket, a personal bank account and the farm account.
- **[Skills, XP and levels](07-skills.md)**: Give XP in FSCore's nine skills, read levels and titles, and unlock things at a level.
- **[Walk-up prompts and compass markers](08-interaction.md)**: Show "R  Do something" when a player walks up to a spot, and point the way with a compass marker.
- **[The F9 radial menu](09-radial-menu.md)**: Add your mod's actions to FSCore's F9 radial menu - into a standard category or a wedge of your own.
- **[Phone texts and notifications](10-phone.md)**: Text a player on their FSCore phone, or pop a notification - from your mod.
- **[Chat commands](11-chat-commands.md)**: Add your own /commands to FSCore's chat command box.
- **[Events: react to what happens in FSCore](12-events.md)**: Listen for new days, level-ups, players joining, items used and more.
- **[Saved data](13-data-contract.md)**: Save your mod's data inside FSCore's save file - kept with the savegame and sent to every player.
- **[Multiplayer: ask the server](14-integration.md)**: The one pattern every FSCore mod needs: a player's machine asks, the server checks and does it.
- **[Players, licences and farm roles](15-players.md)**: Read FSCore's player profiles, licences, farm roles and permissions, vehicle licences and server settings.
- **[For map makers](16-map-makers.md)**: Make your map FSCore-ready without writing a single line of Lua: a layout file, and objects FSCore finds by name.

## Ship it

- **[Example mod: Lemonade Stand](17-examples.md)**: A complete, working FSCore companion mod in about 250 lines - download it, play it, copy it.
- **[FSCore Compatible: icon template and badge](18-branding.md)**: Show players your mod works with FSCore: the official icon template with the FSCore logo in the corner, and how to say it.
- **[Cheat sheet: every public function](19-api.md)**: One page with every FSCore function companion mods can use, where it runs, and a link to its guide.

## Getting help

Ask on the [FSCore Discord](https://discord.gg/xd9B6uSEjV), or open an [Integration Help issue](https://github.com/RocklandUSA/FS25_FSCore/issues/new?template=integration_help.yml) with the Lua you tried, what you expected and what happened.

These pages match FSCore 1.0.0.4, and everything here keeps working in FSCore 1.1.0.0.
