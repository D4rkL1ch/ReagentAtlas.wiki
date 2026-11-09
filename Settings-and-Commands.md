# Settings and Commands

Everything can be done without typing. The slash commands are shortcuts.

## Opening settings

Any of these, except in combat:

- **Esc → Options → AddOns → Reagent Atlas**
- Right-click the minimap icon or its entry under the AddOns button by the minimap
- The gear in the [[Reagent Browser]]
- `/ratlas config`

## Options

| Option | Default | What it does |
| --- | --- | --- |
| Reagent browser: **Open** | | Opens the [[Reagent Browser]]. |
| Tracking list: **Open** | | Opens the [[Tracking List]]. |
| **Item tooltips** | On | Adds recipes, tier and owned counts to item [[Tooltips]]. |
| **Bag markers** | On | Shows [[Bag Markers]] on items at or above the minimum tier. |
| **Minimap icon** | On | Shows the round minimap icon. Reagent Atlas is always listed under the AddOns button by the minimap too. |
| **Use Auctionator prices** | On | Uses Auctionator scans for tiers, prices and crafting profit. See [[Value Tiers]]. |
| **Tracking list sound** | On | Plays a sound when a [[Tracking List]] goal is met. |
| **Loot alerts** | On | Shows [[Loot Alerts]]. |
| **Loot alert sound** | On | Plays a sound with loot alerts. |
| **Record loot locations** | On | Remembers where you loot reagents and recipe items for the [[Loot Map]]. |
| **Minimum tier for markers** | Valuable | Bag items below this tier get no pip. |
| **Minimum tier for loot alerts** | Keep! | Looted reagents below this tier don't alert. |
| **World map shows** | Tracked and selected | Which [[Loot Map]] spots show on the world map and minimap: nothing, tracked and selected reagents, or everything looted. |

### Status & characters

A subpage under Reagent Atlas in the settings:

- **Status**: addon version, recipe data build, and where prices come from.
- **Characters**: every character Reagent Atlas knows about, with when it was last seen. **Forget** removes a deleted character's saved professions and item counts, after asking you to confirm. The data comes back if you log in on that character again.
- **Recipe data check**: recipes your characters have learned that are missing from Reagent Atlas's data. Only profession windows opened this session are checked. If you see entries here, please [report them](https://github.com/D4rkL1ch/ReagentAtlas/issues).

## Minimap icon

| Click | Opens |
| --- | --- |
| Left-click | [[Reagent Browser]] |
| Shift-click | [[Tracking List]] |
| Right-click | Settings |

Drag the icon to move it around the minimap. The same clicks work on the entry under the AddOns button.

## Slash commands

| Command | What it does |
| --- | --- |
| `/ratlas` | Open or close the [[Reagent Browser]]. |
| `/ratlas track` | Open or close the [[Tracking List]]. |
| `/ratlas config` | Open the settings. |
| `/ratlas version` | Print the version, recipe data build and price source. |
| `/ratlas forget Name-Realm` | Remove a deleted character's data. Case-sensitive, e.g. `Thrall-Stormrage`. |
| `/ratlas diff` | List learned recipes missing from the recipe data (profession windows opened this session). |
| `/ratlas lootdebug` | Until you reload, print every loot message and why it did or didn't [alert](Loot-Alerts), plus what the [[Loot Map]] recorded and each map refresh. |
| `/ratlas help` | List the commands. |
