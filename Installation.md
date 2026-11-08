# Installation

Reagent Atlas runs on the **WoW Forever** client (1.60.x). It has no required dependencies. [Auctionator](https://www.curseforge.com/wow/addons/auctionator) is optional and adds auction house prices (see [[Value Tiers]]).

## From an addon manager

Packaged releases for Wago and CurseForge are coming. Until then, install manually.

## Manually

1. Download the repository: on the [main page](https://github.com/D4rkL1ch/ReagentAtlas), click **Code → Download ZIP**.
2. Unzip it and rename the folder to exactly `ReagentAtlas` (GitHub adds `-main` to the name).
3. Move that folder into your Forever client's `Interface\AddOns\` folder, so you end up with `Interface\AddOns\ReagentAtlas\ReagentAtlas.toc`.
4. Start the game or type `/reload`. On the character screen, under **AddOns**, make sure Reagent Atlas is enabled.

The download also contains developer files (`tools/`, `docs/`, `SPEC.md`). They do nothing in-game and are safe to delete. Developers can use `tools/deploy.ps1` instead, which copies only the addon files (see [[Development]]).

## First steps after installing

Reagent Atlas can only learn about a character while you're logged in on it:

- **Recipes:** open each profession window once per character. After that, new recipes are recorded as you learn them.
- **Bank:** open the bank once per character (and the warband bank once) so its contents are counted.
- **Professions and skill ranks** are read automatically at login.

Until you do this, alt highlighting and owned counts will be incomplete.

## Updating

Replace the `ReagentAtlas` folder with the new one. Your saved data (tracked characters, tracking list, settings) is kept in `WTF\Account\<account>\SavedVariables\ReagentAtlas.lua` and survives updates.

## Uninstalling

Delete `Interface\AddOns\ReagentAtlas`. To remove the saved data too, delete `ReagentAtlas.lua` (and `ReagentAtlas.lua.bak`) from the SavedVariables folder above.
