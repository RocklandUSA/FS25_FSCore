# FSCore Compatible: icon template and badge

*Show players your mod works with FSCore: the official icon template with the FSCore logo in the corner, and how to say it.*

Players look for **FSCore Compatible** mods. Every mod that plugs into FSCore makes the whole FSCore world bigger: for players, for servers and for **you**. Make it easy to spot.

## The icon template

Use our template for your mod icon: the **FSCore logo in the top-left corner** and a **coloured ring** that tells players your mod's category at a glance. Put your own art inside the ring.

| Ring | Category | Download |
|---|---|---|
| Green | economy, money, trading, shops | [green.png](icon-templates/green.png) |
| Yellow | trades, jobs and roles | [yellow.png](icon-templates/yellow.png) |
| Orange | survival, crafting, food, fishing | [orange.png](icon-templates/orange.png) |
| Purple | property, housing and vehicles | [purple.png](icon-templates/purple.png) |
| Blue | communications and social | [blue.png](icon-templates/blue.png) |
| Red | emergency services | [red.png](icon-templates/red.png) |
| Cyan | utilities and tools | [cyan.png](icon-templates/cyan.png) |
| No ring | anything else (logo only) | [noring.png](icon-templates/noring.png) |

The dark background is the standard **FS25 mod icon background**, which GIANTS asks for on ModHub. Keep it.

**How to make your icon:**

1. Download the template for your category (512 x 512 PNG).
2. Put your art **inside the ring**: one clear object, no text (text is unreadable at mod-list size).
3. Don't cover or move the FSCore logo in the corner.
4. Export as **DDS, 512 x 512, DXT1 (BC1), no mipmaps**. GIANTS Texture Tool, Paint.NET or GIMP with a DDS plug-in can all do it. ModHub refuses DXT5 and mipmaps for mod icons.
5. Point to it in `modDesc.xml`: `<iconFilename>icon_yourMod.dds</iconFilename>`.

The [Lemonade Stand example](17-examples.md) icon is made exactly like this (green ring: it's about selling).

## Say it in your description

Put this line at the end of your ModHub or mod page description, so players can find out more:

```text
FSCore Compatible - plugs into FSCore's backpack, stores and money. FSCore is free: fscore.gg
```

List the FSCore features your mod uses ("backpack, stores and money"). Players love knowing what they get.

## Rules for using the FSCore name and logo

- Use the template and the line above for mods that **really** plug into FSCore.
- Don't make your mod look like an official RocklandUSA Gaming mod: no "FSCore" at the start of your mod's title, and no FSCore logo as your whole icon.
- Your mod is yours. Using the template doesn't give us any rights to it.
- Tell us about it [on Discord](https://discord.gg/xd9B6uSEjV): we love sharing FSCore-compatible mods with our players.

---

[All pages](README.md) · Also on [fscore.gg/modders/branding](https://fscore.gg/modders/branding/)
