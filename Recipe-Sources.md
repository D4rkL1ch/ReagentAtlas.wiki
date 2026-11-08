# Recipe Sources

The game only tells an addon which recipes your character **already knows**. To show every recipe and where to get the ones you don't know, Reagent Atlas ships its own recipe database.

## Where the data comes from

- **Recipes, reagents, skill levels and items** are generated from the WoW Forever client's own data tables, so they match the game build they were made from.
- **Where to get a recipe** (vendors, drops, quests, containers) comes from [QuestieDB](https://github.com/Questie/QuestieDB), the database behind the Questie addon, including its corrections from Forever players.
- **Required reputation** comes from the client data.
- **Vendors you visit yourself**: when you open a merchant window, Reagent Atlas notes which recipe items it sells. These sightings come from Forever itself, so they're shown first, as confirmed. They are stored only on your computer. Nothing is bought.

## What you'll see

For a recipe none of your characters knows, Reagent Atlas shows what it has:

- **Vendor** name and zone, with a faction note.
- **Drop**: from which creatures, or the main zones if many drop it.
- **Quest** reward.
- **Container** or chest.
- **Reputation** required, as a hint even when no vendor is known.
- **Trainer (likely)** for recipes without a recipe item. This is an inference.

When any of this is unconfirmed for Forever, a note says so.

## How reliable it is

Many named sources are from Classic-era data and haven't been confirmed in Forever yet. In the 1.60.1 data, about a third of the roughly 2,500 recipes have a named source. Many recipes new to Forever have no known source yet. Coverage improves as QuestieDB's Forever data grows and as the addon's data is rebuilt.

If you find a recipe somewhere Reagent Atlas doesn't know about, or a source that's wrong in Forever, please [open an issue](https://github.com/D4rkL1ch/ReagentAtlas/issues).

## Data out of date?

The recipe data is built for a specific client build. If the game updates and the data hasn't been rebuilt yet, Reagent Atlas tells you once in chat. Everything keeps working, but new or changed recipes may be missing until an update.
