# Loot Map

Reagent Atlas remembers where you looted reagents and recipe items, and what dropped them, then shows those spots on the world map and the minimap. Every character on your account adds to the same map.

## What gets recorded

- **Reagents and recipe items** only. Other loot is ignored.
- **Where**: the zone and the spot, rounded to 1% of the map, so farming one place adds to a counter instead of making new points. Loot in a cave is placed on the zone around it. Inside dungeons the game gives no position, so that loot is counted for the dungeon but gets no pin.
- **What from**: the mob, the herb or ore node, fishing, or a container opened from your bags. Mob names come from your target, node names from your gathering cast. Containers from your bags say nothing about a place, so they count only as a source.
- **Only what you take**. Items you leave in the loot window don't count.

Nothing is recorded until you loot something with this version installed.

## On the world map

Each looted spot shows the icon of the item looted most there. Spots where you looted more get bigger pins. Hover a pin to see the items, how many of each, and what they mostly came from. Clicks go through to the map.

## On the minimap

The same items' spots show on the minimap when they're within its range on your current map. Pins follow the minimap's zoom, turn with **Rotate Minimap**, and work with round and square (ElvUI) minimaps. Spots out of range are hidden.

## Which items are shown

The **World map shows** setting (it covers the minimap too):

- **Tracked and selected** (default): reagents on your [[Tracking List]], with or without a goal; the reagents of tracked recipes; and the reagent selected in the [[Reagent Browser]].
- **Everything looted**: every reagent and recipe item you've looted.
- **Nothing**: no pins.

## In the browser

The [[Reagent Browser]]'s detail pane shows **Looted at**, e.g. *Elwynn Forest 52, Westfall 8 · mostly Copper Vein*. The **Map** button opens the world map on the zone where you looted it most. It doesn't work in combat.

## Settings

In [[Settings and Commands]]:

- **Record loot locations**: turn recording on or off. What's already recorded stays.
- **World map shows**: see above.

## Troubleshooting

- **No pins at all**: check **World map shows**, and that the item is tracked or selected. Pins only cover loot from after you installed this version.
- **Just updated and nothing works**: exit the game completely and start it again. `/reload` doesn't load files that are new in an update.
- Type `/ratlas lootdebug` and loot something. Until you reload, chat shows every loot message, what the loot map recorded (`map:`), and how each world map refresh went (`pins:`). Please include that output when you [report a bug](https://github.com/D4rkL1ch/ReagentAtlas/issues).
