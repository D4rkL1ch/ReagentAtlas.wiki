# Installation

Reagent Atlas runs on the **WoW Forever** client (1.60.x). It has no required dependencies. [Auctionator](https://www.curseforge.com/wow/addons/auctionator) is optional and adds auction house prices (see [[Value Tiers]]).

## With an addon manager (recommended)

Reagent Atlas is on [Wago](https://addons.wago.io/addons/b6mzZzKP).

- **WagoApp** or **WowUp**: choose *World of Warcraft: Forever* as the game, search for **Reagent Atlas** and click **Install**. Both keep it up to date for you.

## Manually

1. Download the latest `ReagentAtlas-<version>-forever.zip` from [Wago](https://addons.wago.io/addons/b6mzZzKP) or the [GitHub releases](https://github.com/D4rkL1ch/ReagentAtlas/releases) (under **Assets**).
2. Extract it into your Forever client's `Interface\AddOns\` folder, so you end up with `Interface\AddOns\ReagentAtlas\ReagentAtlas.toc`.
3. Start the game or type `/reload`. On the character screen, under **AddOns**, make sure Reagent Atlas is enabled.

Don't use GitHub's **Code → Download ZIP** button: that's the source code, with developer files and no version number. Developers should see [[Development]].

## First steps after installing

Reagent Atlas can only learn about a character while you're logged in on it:

- **Recipes:** open each profession window once per character. After that, new recipes are recorded as you learn them.
- **Bank:** open the bank once per character (and the warband bank once) so its contents are counted.
- **Professions and skill ranks** are read automatically at login.

Until you do this, alt highlighting and owned counts will be incomplete.

## Updating

An addon manager updates it for you. By hand, delete the old `ReagentAtlas` folder and extract the new zip in its place. Your saved data (tracked characters, tracking list, settings) is kept in `WTF\Account\<account>\SavedVariables\ReagentAtlas.lua` and survives updates.

## Uninstalling

Delete `Interface\AddOns\ReagentAtlas`. To remove the saved data too, delete `ReagentAtlas.lua` (and `ReagentAtlas.lua.bak`) from the SavedVariables folder above.
