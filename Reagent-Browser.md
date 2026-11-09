# Reagent Browser

Open it with `/ratlas`, by left-clicking the minimap icon, from the AddOns button by the minimap, or with the **Open** button in [[Settings and Commands]]. The window can be moved and remembers where you left it. Close it with its **X**, `/ratlas` again, or the minimap icon. (Esc doesn't close it.)

The browser has two tabs: **Reagents** and **Crafting**. It remembers which one you used last.

On every list, hovering a row shows the item's tooltip, and modified clicks work as on an item link: **Shift-click** links it in chat, **Ctrl-click** previews it in the dressing room.

## Reagents tab

Every reagent in the game, sorted by [value tier](Value-Tiers), then score, then name.

**Filters** (left side; saved between sessions, the search box isn't):

- **Search** by name.
- **Profession**: only reagents that profession uses.
- **Minimum tier**.
- **Owned**: only items you have on any character.
- **Craftable**: only reagents used in a recipe one of your characters knows.
- **Safe to sell**: items you own that nothing of yours needs. That means no character has a profession that uses them or a class that casts with them, they aren't on your [[Tracking List]], and they rate Useful or lower. While it's on, it replaces the Owned and Minimum tier filters.

**Detail pane** (right side), for the selected reagent:

- Tier, AH price (with Auctionator) and vendor price.
- How many you own, how many recipes use it, and how many of those your characters can craft.
- Where your items are, per character.
- **Looted at**: where you looted it and what from, from the [[Loot Map]].
- Every recipe that uses it, marked by who knows it, and where to get the ones nobody knows (see [[Recipe Sources]]).
- **Track** adds it to the [[Tracking List]]; **+** on a recipe row tracks that recipe.
- **Map** opens the world map on the zone where you looted it most (not in combat). Selecting a reagent also shows it on the [[Loot Map]].

Clicking a recipe row opens it on the Crafting tab.

## Crafting tab

The other way round: every recipe and what it makes, around 2,500 of them.

**Search** matches the item or the recipe name, so *Copper Bar* and *Smelt Copper* find the same row.

**Filters** (saved; the search isn't):

- **Profession**.
- **Known**: a character of yours knows the recipe.
- **Reagents in hand**: you have enough for one craft, counted across all characters.
- **Can learn**: one of your characters has the profession and enough skill, but doesn't know it yet. For trainer recipes, this compares your skill with where the recipe turns yellow, which is a little above the real requirement.
- **Sort by**: skill (highest first) or, with Auctionator, **profit** (best first). Recipes without a known profit follow, sorted by skill.

**Detail pane**:

- The reagents with **have / need**. Click one to open it on the Reagents tab.
- Who knows the recipe, or where to get it.
- **Crafting value** (with Auctionator): cost per craft, what the result sells for, and the profit after the 5% auction house cut. Reagents count at the vendor price if a vendor sells them for less than the AH, otherwise the AH price. Deposits aren't included. If a reagent has no recent price, the cost is shown as unknown.
- **Track** adds the recipe to the [[Tracking List]].
- **Used as reagent** appears when the crafted item is itself a reagent, and opens it on the Reagents tab.

The Crafting tab is built the first time you open it, because it asks the game for every crafted item. The first open can take a moment.

## Buttons in the title bar

- The **gear** opens [[Settings and Commands]].
- The **tracking list** button opens the [[Tracking List]].
