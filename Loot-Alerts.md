# Loot Alerts

When you loot something worth noticing, Reagent Atlas plays a sound and shows a short notice at the top of the screen, with the same details in chat.

You get an alert for:

- **A recipe item one of your characters could learn**. The notice says *Could learn* with each character's rank, as on its [tooltip](Tooltips), and who already knows it.
- **A reagent at or above the minimum tier**. By default only **Keep!**. The notice shows its [tier](Value-Tiers) and AH price, then each of your characters who knows recipes that use it, with up to three of those recipes (you in green, alts in blue). If none of them does, it says so.

Only items **you loot** count: from mobs, gathering and containers. Quest rewards, purchases and crafted items don't.

## Details

- Looting several such items at once gives **one** notice (up to three items, then *+N more, see chat*) and **one** sound.
- The **same item stays quiet for 10 minutes**, so farming doesn't flood you.
- The notice can't be clicked (clicks go through to the game) and fades after 8 seconds.

## Settings

In [[Settings and Commands]]:

- **Loot alerts**: turn alerts on or off.
- **Loot alert sound**: turn the sound on or off.
- **Minimum tier for loot alerts**: the lowest tier that alerts for reagents. Recipe items alert whenever one of your characters could learn them, whatever this is set to.

## Troubleshooting

If you loot something that should have alerted and it didn't, type `/ratlas lootdebug`. Until you reload, every loot message is printed to chat with the reason it did or didn't alert. Please include that output when you [report a bug](https://github.com/D4rkL1ch/ReagentAtlas/issues).
