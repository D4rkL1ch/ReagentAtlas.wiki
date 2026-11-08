# FAQ

### My alt's recipes don't show up.

Log in on that alt and open each of its profession windows once. Reagent Atlas can only read the recipes of the character you're logged in on, and only from an open profession window. After that, newly learned recipes are recorded automatically.

### My owned counts are too low.

Bank contents can only be read while the bank is open. Open the bank (and the warband bank) once on each character. Bags are counted automatically.

### An item shows nothing.

Reagent Atlas only shows items that a recipe uses, spell reagents, recipe items and crafted items. Everything else gets no lines. Also check that **Item tooltips** is on in [[Settings and Commands]].

### I don't see any AH prices.

You need [Auctionator](https://www.curseforge.com/wow/addons/auctionator) installed, with a scan from the last 7 days, and **Use Auctionator prices** on. `/ratlas version` shows the price source and, if Auctionator stopped working, why.

### Why is something "Keep!" that sells for nothing on my server?

Tiers are a prediction from recipe data, not a price. Auctionator prices nudge them, but don't replace them. See [[Value Tiers]].

### Does Reagent Atlas do anything automatically?

No. It never loots, sells, buys, posts or scans for you. It only reads what's in your bags, your profession windows and Auctionator's data, and displays it.

### Can I close the browser with Esc?

No. Supporting Esc would need an extra global name, and Reagent Atlas keeps to one. Use the window's **X**, `/ratlas`, or the minimap icon.

### I deleted a character. How do I remove it?

Settings → Reagent Atlas → **Status & characters** → **Forget**, or `/ratlas forget Name-Realm`.

### Does it work with my bag addon?

The [[Bag Markers]] work with the default bags and ElvUI. Everything else works with any bag addon.

### Settings won't open.

The settings panel can't open during combat. Try again after the fight.

### I found a bug.

Install [BugSack](https://www.curseforge.com/wow/addons/bugsack) and [BugGrabber](https://www.curseforge.com/wow/addons/bug-grabber) to capture the error, then [open an issue](https://github.com/D4rkL1ch/ReagentAtlas/issues) with:

- The error text from BugSack.
- What you were doing.
- The output of `/ratlas version`.
