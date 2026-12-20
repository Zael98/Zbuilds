# Zbuilds

Builds are refreshed from the sites every day; a new version is published whenever any of them changes.

## Changing spec

- **No more lower talent ranks offered for your bars**: when you change spec the game teaches a talent's spell again (Seal of Command's rank 1, for example), and the "New spells" window offered it even with a higher rank already on your bars. A rank lower than one you have, on your bars or known, is left out now.
- **The spellbook's trainer list leaves out talent spells your spec does not have**: the higher ranks of a spell a talent teaches (Seal of Command, Holy Shock, Mortal Strike...) are only listed while you have that talent.

## New spells onto your action bars

- **When you learn a spell or a new rank** (at the trainer, from a quest or a talent), a small "New spells" window lists it.
- With a **lower rank on your bars**, "Replace" puts the new rank on every button that has the old one. Learning several ranks at once offers only the highest.
- **Not on your bars**, "Place" puts it on your cursor: click the action bar button you want it on.
- Passive spells and spells already on a bar (the game places some itself) are left out. Bars cannot be changed in combat, so the window waits for the end of it, and nothing changes while you hold something on the cursor.
- It can be turned off in Options.

## New source: wowforever.gg

- **wowforever.gg**: its level 60 builds for every spec, for dungeons, raids and PvP, and its leveling build of each spec with the point order level by level (about 100 builds).
- Builds that use a talent the current tree does not have yet are left out until the game has it.

## Gear advice

- **Item tooltips say whether an item is an upgrade for your specialisation**: "Zbuilds (Fury): 12% better" in green, or worse in red, compared with what you wear in that slot (the weaker of two rings, trinkets or one-handers; main and off hand together for a two-hander). An empty slot says it is an upgrade. It works on quest rewards, loot and vendors.
- Your specialisation is the talent tree with most points (or your selected build's before you have any). Each role weighs the item's stats: strength, agility, hunters, feral druids, tanks, casters and healers. Effects written as text on the item ("+1% critical strike") are not counted.
- It can be turned off in Options.

## Trainer in the spellbook

- **A trainer panel beside the spellbook** (its spellbook tab): every spell of your class trainer and the level that brings it. First what you can learn now, with the total cost and each price in red when your gold does not reach it. Then each coming level with its new spells and ranks. Old ranks you skipped are left out, as in the trainer reminder.
- Hovering a spell shows the game's tooltip with the level and the cost. "Show learned spells" adds the ones you already have.
- The close button folds it to a book on the window's edge; a click on the book brings it back. It is remembered for the account.

## Sites read again

- **Icy Veins**: its builds moved to each guide's "Talents" page, and its links now carry the version of its calculator. They are read again (44 builds, from about 11).
- **Warcraft Tavern**: its builds moved from the class guides to one guide per spec (24 builds, from 4).
- **Method**: its new build format is read again (13 builds, from 1).
- **WoW Forever Talent**: its point plans are read again (9 builds, from 1).
- Import link: Icy Veins links with the version at the end ("…~70888-0650090c") import as before.

## Game build 1.60.1.70374 — new talent trees

- The talent trees of every class changed with this beta build: builds come from the sites' new trees.
- Builds saved from the old trees are no longer offered (their points would land on other talents). Fewer builds for now; they come back as each site updates its guides.

## v0.10.0 — Two more build sites

- **RankedBoost**: its builds for every class (DPS, healing, tanking, PvP and leveling).
- **WoW Forever Talent** (wowforevertalent.com): its own level 10–20 plans, with their point order. The guides it copies from other sites are left out, so a build is not counted twice.
- Both get their own source filter; a build that another site also recommends is shown once, with "also recommended by".
- The build bar on the talent window no longer shows on the spellbook tab.

## v0.9.0 — Options, Train all and smarter reminders

### ⚙️ Options
- New **Options** tab (also `/zb options`): turn the banner and its sound on or off, choose what it shows (next talent, Legacy challenges), the trainer list in the chat, the minimap button, and how long the banner stays (4, 6, 10 or 15 s).
- **Preview** buttons for the level-up and the Legacy banners.

### 🎉 Banners
- The level-up banner now also shows the **next talent** of your build.
- A banner when you **complete a Legacy challenge**, with the perk your plan wants next.

### 📜 Trainer
- **Train all** button on the trainer window: learns everything you can in one click; Shift-click learns only what is on your action bars.
- Spells you know but **do not have on your action bars** are shown in grey as optional, with what the rest costs.
- **Next 5 levels**: how much gold the coming levels will ask for.
- **Hunter pets and warlock demons**: their abilities are no longer listed as yours; you get the upgrades your pet or demon can learn instead. Rogue poisons are listed once you have their first rank.

### Behind the scenes
- Every release, daily ones included, is now tested before it is published.
- If Wowhead fails, the trainer prices of the last good update are kept.

## v0.8.0 — Legacy, challenges and trainer

Zbuilds becomes a progression addon: besides talent builds, it now plans your Legacy points, tracks the Legacy challenges and reminds you of your trainer.

### 🏛️ Legacy planner
- New **Legacy** tab next to Talents.
- The three Legacy trees (**Professions**, **Adventure**, **Resourcefulness**) with your learned ranks, read live from the game.
- Points **available**, **spent** and **earned on the account** (out of 81, like the game's window).
- **Plans by goal** from WoW Forever Builds: Leveling alts, Professions and gold, Travel camping and upkeep, Dying and recovering, Reputation and PvP.
- Each plan is drawn over the trees with its **point order** and the **next perk** to take, respecting every unlock requirement.
- Reminder that Legacy points **cannot be refunded**.

### 🏆 Legacy challenges
- All **66 challenges**, done and pending, with progress bars (levels, professions, honor, reputations, raids…).
- **Sorted by ease**: what you are closest to comes first.
- **Hide done** to see only what is left.
- **Click** a challenge to open it in the game's Legacy Challenges window.

### 📜 Trainer reminder
- When you **level up**, an animated banner in the middle of the screen, like the game's own: the **new spells and ranks** your trainer has for you, their icons and tooltips, and the **total cost**.
- Says whether **your gold is enough** or how much you are short.
- Ranks the trainer does not sell are named apart, with where they come from (**quest**, **drop**, **vendor**).
- Prices from Wowhead, replaced by the **real prices** (reputation discount included) the first time you open your trainer.
- `/zb trainer` shows the list any time; `/zb trainertest` previews the banner.

### Other
- Everything translated into the 11 languages.
