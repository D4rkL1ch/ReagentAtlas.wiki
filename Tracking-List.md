# Tracking List

A small window that follows the recipes and reagents you care about, and tells you when you have enough.

**Open it** with `/ratlas track`, **Shift-click** on the minimap icon or its AddOns-button entry, the button in the [[Reagent Browser]], or **Open** in [[Settings and Commands]]. It can be moved, stays open across reloads, and can be left open in combat.

## Adding things

- In the [[Reagent Browser]], select a reagent or recipe and click **Track**.
- On a recipe row in the browser, click **+**.

Any recipe can be reached from any of its reagents, so you can find it from whichever material you're looking at.

## What it shows

- **A tracked recipe** lists each reagent with **have / need**, then who knows the recipe, or where to get it. Click the recipe to fold or unfold it.
- **A tracked reagent** shows how many you own, optionally against a goal.

Counts are account-wide: bags and banks of every character, plus the warband bank. A goal can be met by items sitting on an alt; hover a row to see where they are.

Each entry counts on its own. Two recipes that both need 5 bars are both satisfied by the same 5 bars. Use the shopping list below to see what you need for all of them together.

## Goals

Click a count to set a goal in the box at the bottom of the window:

- **For a reagent**: how many you want. Leave it empty to remove the goal.
- **For a recipe**: how many times you want to craft it. The needed reagents are multiplied. Empty means one craft.

When a goal goes from **not met to met**, you get a raid-warning style message, a line in chat and a sound. Turn the sound off with **Tracking list sound** in [[Settings and Commands]].

- A goal you already meet when you set it doesn't alert. Only a later gain does.
- A goal that drops below its target again (you used or sold the items) re-arms and alerts again next time.
- A met goal stays quiet across relogs.
- A reagent without a goal never alerts.

## Shopping list

Switch views with the button at the top. The shopping list adds up **everything all your tracked recipes need** and shares your stock out across them, then shows:

- **What's still to get**. Items vendors sell are marked.
- **What to craft first**, and which of your characters can craft it. If you're short of something one of your characters can make (bars from ore, for example), it's broken down into what that takes. This isn't done for vendor items or for simple conversions between materials.
- **Totals.**

Extra items from a craft that makes more than one go towards the next thing that needs them.

Reagent goals aren't included in the shopping list, because they are often for the same recipes and would be counted twice.
