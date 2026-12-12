# Changelog

Every version with its download and notes is also on the [Releases page](https://github.com/RocklandUSA/FS25_FSCore/releases).

All notable changes to FSCore are listed here. FSCore is distributed through the GIANTS ModHub: [FSCore on ModHub](https://www.farming-simulator.com/mod.php?mod_id=364584&title=fs2025).

## 1.0.0.4 - hotfix

**You reported it, we fixed it.** Every fix below started as a report from one of you, most of them within 24 hours: [FSCore 1.0.0.4 on GitHub](https://github.com/RocklandUSA/FS25_FSCore/releases/latest) (backup: [Google Drive](https://drive.google.com/file/d/1Kkf0JtPMEv5sLSAy9Ok2IZ4-b-78tttp/view?usp=drive_link)). Everything here comes to ModHub with FSCore 1.1.0.0 in January. Players joining a server that runs 1.0.0.4 need the same file in their own mods folder.

### Your reports, fixed

- **"I can't fetch from the wood beam pallet"** (house building, single player): in single player your game is also the server - the part was picked up, but your own screen was never told, so the card kept saying *Fetch it first*. The part now lands in your hands (single player and the host of a hosted game).
- **"When I remove Map NPCs it also removes this building"** (Hof Bergmann): the check went by object names and the map's vehicle selling point looked like a character. Only real characters are removed now; selling points, placed buildings and anything building-sized always stay.
- **Floating heads** since game patch 1.26: the patch loads an NPC's head and face a few seconds after the map. FSCore looks again in the first minute and removes the whole character.
- **"Already mowed grass in the highlighted area is preventing the mower from cutting"** (Shiftit mowing): every green block your running mower passes over counts now, so a job always finishes.
- **"Can't access the lawn - the gate is locked because you're not the owner"** (Shiftit lawn jobs): while you have a lawn job at a home, you can open and close its gates.
- **"I tried that and couldn't get close enough"** (refuse route): a dumpster joins a route only when the truck has a clear lane to drive its forks in.
- **"One item was inside a building that I could not open"** (Cleanup gig, Zielonka): Cleanup gig junk and scavenger hunt finds never spawn indoors (a roof overhead or walls all round).
- **"Only 12 of 16 backpack slots at 5120 x 2160"** ([#3](https://github.com/RocklandUSA/FS25_FSCore/issues/3)): the backpack, crate and Workbench grids show every slot on any screen shape.
- **"Laggy":** a home-yard clean-up search that caused a small freeze every 5 seconds now works in small steps.

### New Features

- Seven new languages: Spanish, Italian, Brazilian Portuguese ([#1](https://github.com/RocklandUSA/FS25_FSCore/issues/1)), Dutch, Czech, Hungarian and Chinese (Simplified) - 11 in all; licence class names in your language too.
- Bin finds open like a locker: your backpack on the left, the bin's finds on the right.
- Mining: hold the left mouse button to keep swinging the pickaxe or running the rock drill.

### Changes & Improvements

- Houses go on building lots: a new house needs an empty building lot you own or hold the keys to (buy one from the Town Hall). Farm fields don't count.
- Backyard builds (shed, raised beds, compost bin, log store, pergola, chicken coop, greenhouse) go in the yard of a home or lot you hold the keys to.
- The store only sells what you can use: plans and kits need a lot, garden supplies need a raised bed or greenhouse, chicken feed needs a coop, drill bits need the rock drill's Mining level. A kit unlocks as soon as its plan is set out. Existing builds stay where they are.
- Redrawn: the Pet Shelter's dogs, bed, bowl and ball in the new icon style.

### Info

- Made for game patch 1.26. Installs over 1.0.0.0 to 1.0.0.3: servers and saves carry on, nothing to reset.

## 1.0.0.3 - hotfix (download replaced by 1.0.0.4)

Your reports and ideas from the last few days, as a download: [FSCore 1.0.0.3 (Google Drive)](https://drive.google.com/file/d/1Kkf0JtPMEv5sLSAy9Ok2IZ4-b-78tttp/view?usp=drive_link). The 1.0.0.2 update is still in review at GIANTS; everything below comes to ModHub with FSCore 1.1.0.0 in January. Players joining a server that runs 1.0.0.3 need the same file in their own mods folder.

### New Features

- Move your own money into your farm: Phone > Finances > Transfer > To my farm (current, savings or business account into the farm you belong to; one way only; admins can switch it off in the Economy settings).
- Building: hold the left mouse button to keep working - the hammer, trowel, saw and roller keep swinging at their normal pace.

### Changes & Improvements

- Redrawn: more than 200 item icons in the base game's icon style.
- Fixed: farm wages could stay paused for a whole shift on a server; fields your farm has a contract on count as your farm's ground; every clock-out notes paused minutes and why (Farm Manager > Activity).
- Fixed: the vehicle rental kiosk could throw a Lua error ("attempt to index nil with 'price'") when its vehicle list in your settings folder was missing or empty - the built-in vehicles are used then.
- Fixed: the rental kiosk took money for a vehicle you weren't licensed to drive - it now shows what you need and never charges.
- Fixed: a Giggit parcel could wait inside a production building - it is now placed on open ground outside.
- Fixed: Cleanup gigs on a map without a junk dump - they now appear once an admin places one (Map Essentials > Junk dumps), with a clear message instead of "Draw a Junk Dump zone first".
- Fixed: taking bin finds with 1 / 2 also switched your hand tool (chainsaw, flashlight).
- Fixed: food stored in a locker or container came back fully fresh - it keeps its condition.
- Fixed: the RIB 400 E electric outboard was silent.

### Info

- Made for game patch 1.26. Installs over 1.0.0.0, 1.0.0.1 or 1.0.0.2: servers and saves carry on, nothing to reset.

## 1.0.0.2 - hotfix (submitted to ModHub; download replaced by 1.0.0.3)

A fix update for multiplayer, submitted to ModHub as an update. It replaces 1.0.0.1, which never reached ModHub. The Google Drive download now gives 1.0.0.3, which includes everything in 1.0.0.2.

### Changes & Improvements

- Fixed: a Giggit delivery comes back on your phone when you rejoin a server in the middle of it. Before, the phone showed no delivery, no drop-off and no way to cancel, and every new gig was refused as "already active" until the job timed out. The server now sends your running delivery when you join, open the Giggit app or are refused a gig as "already active".
- Includes both 1.0.0.1 fixes below.

### Info

- Made for game patch 1.26 (modDesc descVersion 117).
- Installs over 1.0.0.0 or 1.0.0.1: servers and saves carry on, nothing to reset.

## 1.0.0.1 - hotfix (replaced by 1.0.0.2)

A fix update for multiplayer. It was replaced by 1.0.0.2 before it reached ModHub; the download link now gives 1.0.0.2.

### Changes & Improvements

- Fixed: trash cans, bins and dumpsters on the map can now be searched on multiplayer servers (they answered "Cannot salvage right now: not_ready"). The anti-cheat check on bin searches now confirms that the player is standing at a real bin instead of refusing every bin.
- Fixed: when the Salvage Buyer cannot finish a sale on a server, the sell screen now says why instead of staying on "Selling...".

### Info

- Installs over 1.0.0.0: servers and saves carry on, nothing to reset.

## 1.0.0.0 - first ModHub release

Released on the GIANTS ModHub on 7 December 2026. The first public release of FSCore - Rural Life Simulation Framework for Farming Simulator 25: one mod, 50 switchable modules, 44 phone apps, in English, German, Polish and French, for singleplayer, multiplayer and dedicated servers. Full notes: [docs/RELEASE_NOTES_1.0.0.0.md](docs/RELEASE_NOTES_1.0.0.0.md).

### Main systems

- **Phone** (`/`) with 44 apps: messages and social apps, Finances, Navigation with turn-by-turn directions, Identity, Keys, backpack, crafting, jobs, reputation, Town Hall news, and the farm apps PlotView, HerdSync, SimpliBarn, SiloView, Productions and Farm Stats
- **Character and identity:** character creator, ID card, licences and training, the My ID screen with the overall FSCore level
- **Money:** pocket cash and ATMs, current, savings and business accounts, invoices, income tax, VAT and property tax, credit rating, mortgages and dealership finance, loan details in the Finances app
- **Homes and Real Estate:** Lizard Realty homes to buy outright or with a mortgage, interiors, Home Decor with almost 300 furniture pieces and nearly 90 plants and garden pieces, seats, spare keys, house demolition for rebuilding
- **Construction:** building lots, house plans and kits (Ranch House, Harvest House), garden builds and raised-bed gardening, built stage by stage with hand tools, a colour scheme for each finished house
- **AutoPlot:** a Town Hall field becomes a planned neighbourhood with streets, street lights, lawns and lots for sale; street names and home addresses on every road
- **Community projects that unlock features:** Car Dealership (FSCore's dealership, mechanic and towing calls), Post Office & Parcel Depot (mail and parcel rounds), Self-Storage Yard (storage units), Co-op Grain Elevator (the Farmers Co-op with +10 % grain prices and massive storage, a truck scale). Town Hall shift pay, builders' plaque and hammer trophies, tower crane and man basket on the elevator, `fscUnlock` admin override, listed in Map Audit
- **Jobs:** Shiftit company shifts (mail, parcels, propane, towing, kerbside refuse, warehouse forklift, Lizard Lawncare mowing) with ranks and work clothes; Giggit gigs; Farm Eats deliveries; time-clock pay with roles, permissions and payroll
- **Progression:** nine skill trees with ten levels and titles each, leaderboards, Competitions with an overall standing, colour-coded level chips on name tags, farming ranks, medals and Farmer of the Week
- **The mine:** lift, dig sections, ore veins, pickaxe and rock drill, headlamps and lanterns, ore carts on laid track, finds, mine forge and the Mine app
- **Survival and items:** hunger, thirst and fatigue, food that goes stale, backpack, crates, lockers and farm fridges, crafting, shops and fuel stations with hand-nozzle refuelling, the F9 radial menu
- **Vehicles:** dealership with finance, vehicle keys and locks, personal and farm garages, rentals, a mechanic, equipment licences (optional)
- **Outdoors:** fishing, boating, farm dogs from the Pet Shelter, scavenging and salvaging, mushrooms, the camp chair and fire pit, the EGG RUN arcade cabinet
- **Town:** welcome boards and Town Hall, bulletin boards, a player marketplace for vehicles, the Journey first-day checklist, Seasonal Street Lights, Map Essentials
- **For server owners:** Admin Hub (`F6`) with Map Audit and every admin tool, the FSCore Settings page with 93 live settings, map layouts for the base-game maps, moderation tools, restart backups
