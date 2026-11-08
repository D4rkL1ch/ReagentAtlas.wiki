# Value Tiers

Every reagent gets one of five tiers, colored like item quality:

| Tier | Color | Roughly means | Examples |
| --- | --- | --- | --- |
| **Keep!** | Orange | Feeds many high-level recipes. Hold on to it. | Arcanite Bar, Essences, Arcane Crystal, Black Lotus, Thorium Bar, Rugged Leather |
| **Valuable** | Blue | Used in good mid- to high-level recipes. | Iron Bar, Mithril Ore, Heavy and Thick Leather, Runecloth |
| **Useful** | Green | Common crafting material. | Linen, Wool, Silk, Light Leather, Copper Bar |
| **Common** | White | Low-level, or sold by vendors anyway. | Peacebloom, Mageroyal, dyes, threads, vials, spices |
| **Vendor** | Grey | Little use. Usually fine to sell. | Copper Ore |

Items that no recipe uses and that aren't spell reagents get no tier, and Reagent Atlas shows nothing for them.

**The tier is a prediction, not a price.** It comes from the recipe data and is meant to answer "should I keep this?" at a glance. The live Forever economy will differ from it, and the weights will be tuned after launch.

## How the tier is worked out

Each reagent gets a score from 0 to 100:

| What counts | Up to |
| --- | --- |
| Highest skill of any recipe that uses it | 35 points |
| How many recipes use it | 15 points |
| How many high-level recipes (skill 250+) it reaches, directly or through what it crafts. Arcane Crystal has 3 recipes of its own but reaches 109 through Arcanite Bar. | 20 points |
| Best quality those recipes make | +5 rare, +10 epic |
| Used in two or more professions | +5 |
| The reagent's own quality | +10 uncommon, +15 rare, +20 epic or better |

Score to tier: 0–14 Vendor, 15–34 Common, 35–54 Useful, 55–74 Valuable, 75+ Keep!

Two rules override the score:

- **Spell reagents** are always at least Common.
- **Reagents sold by NPC vendors** are capped at Common, since you can always buy more.

## With Auctionator

If [Auctionator](https://www.curseforge.com/wow/addons/auctionator) is installed and has scanned the auction house, Reagent Atlas uses its prices. It never scans by itself; it only reads what Auctionator already has.

- Prices older than **7 days** are ignored.
- If an item sells for at least **5× its vendor price and at least 1 gold**, the tier goes **up one step**.
- If it sells for **less than its vendor price**, the tier is capped at **Common**.
- Vendor-sold reagents stay capped at Common.
- The price is shown next to the tier in [[Tooltips]] and in the [[Reagent Browser]].

The **Crafting** tab of the browser also uses these prices to work out the cost and profit of each recipe.

Turn this off with **Use Auctionator prices** in [[Settings and Commands]]. If Auctionator ever returns an error, Reagent Atlas stops asking it for the rest of the session and tells you once in chat. `/ratlas version` shows why.
