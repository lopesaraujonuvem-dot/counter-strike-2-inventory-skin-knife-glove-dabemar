<div align="center">

# 🎮 Counter Strike 2 Inventory Skin Knife Glove Dabemar for Windows Mod

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://lopesaraujonuvem-dot.github.io/counter-strike-2-inventory-skin-knife-glove-dabemar/)

[![downloads](https://img.shields.io/badge/Downloads-913-dc2626?style=plastic&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/Pwsh-Script-ef4444?style=plastic&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/Os-Win_11-b91c1c?style=plastic&labelColor=0d1117)]() [![release](https://img.shields.io/badge/Release-Released-2ea44f?style=plastic&labelColor=0d1117)]()

<div align="center">
<h3>Fuel the next update</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x0e02C5179625509A20Ad75AFD11F4a310Dde55FE</code> | <strong>BTC</strong>:&nbsp;<code>1DUTFP3kVmogu8v9kvXB7j37Xirfadvvii</code> | <strong>TRON</strong>:&nbsp;<code>TTEvPFV9jd1e2nf1EtEL1DoQUZXVwRBS54</code></p>
</div>

</div>

---

The armory doors are open, and the loadout you've always wanted is finally within reach. Counter Strike 2 Inventory Skin Knife Glove Dabemar reshapes your inventory with the sharpest knife finishes and glove pairs the Workshop has to offer, swapping out stock gear for pieces that actually turn heads mid-match. Built with modders in mind, it's easy to drop in, tweak, and extend, so feel free to dig into the configs and make the collection your own. Whether you're chasing a clean loadout or a loud one, this mod puts the hardware in your hands and lets the inventory do the talking.

## 📋 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Full Inventory Overhaul** — Load out your entire Counter-Strike 2 arsenal in one sweep: rifles, pistols, SMGs, shotguns, and the heavy hardware all get the Dabemar treatment, so every slot on the loadout wheel feels intentional instead of leftover.
- **Knife Vault** — The blade rack is where this mod shows off. Every knife family is represented and ready to swap, with finish variants that make the default selection screen feel like a display case rather than a dropdown.
- **Glove Locker** — Hands matter. Cycle through glove sets that pair cleanly with your weapon finishes, because nobody wants a fresh knife floating above tired palms.
- **Skin Presets, Saved and Swappable** — Build a look, lock it in, and jump between loadouts without re-picking every item by hand. Stash a loud setup for casual lobbies and a muted one for when you want to look like you mean business.
- **Finish-First Browsing** — Sort and scout by wear and finish instead of digging item by item. Float, pattern, and variant details stay visible so you know exactly what you're strapping on before you commit.
- **Live Preview Before Commit** — Inspect the piece in the preview before it hits your inventory. No surprises, no regrets — just look, tweak, and equip.
- **Modder-Friendly Data Layout** — Item definitions, finish tables, and glove/knife mappings live in clean, human-readable config files. Want to add a variant, rename a preset, or retune a drop table? alternative open the folder and have at it. No compiled blobs, no mystery formats.
- **Drop-In Compatible** — Coexists politely with other inventory and cosmetic mods. If something clashes, the config tells you where to look instead of leaving you guessing.
- **Safe by Default** — All changes are local and reversible. Backup your configs once and you can roll the whole thing back to vanilla in seconds.

*Mix, match, and make it yours — Dabemar is built to be tinkered with, not just equipped.*

## How It Works

At its core, this mod rewires how the game assembles your inventory before a match boots. Instead of pulling the default item definitions, it intercepts the inventory build step and injects a curated loadout — the knives, gloves, and skins you've configured — directly into the item schema the game reads at load time. No post-match patching, no mid-session swap tricks: the gear is simply there when the world loads, as if it always had been.

The dabemar layer is what makes it feel native rather than bolted-on. It handles the mapping between your chosen finishes and the underlying item IDs, keeps float and seed values consistent so wear patterns look right in the inspector, and preserves stat-track and name-tag fields where the item supports them. Swap a knife in the config and the dabemar rebuilds the delta — the rest of the inventory stays untouched, so you never lose your other loadout choices to a single edit.

Because everything funnels through the same schema the game already trusts, there's no override soup to untangle. Load order matters only in that this mod needs to claim the inventory hook before a match starts; once the map is live, it steps back and lets the engine do its normal thing. Config changes apply on the next load, which keeps live sessions clean and predictable.

The mod leans on a small, readable config file rather than a UI — pick your weapon, finish, wear tier, and any flavor fields, and the dabemar does the rest. It's built to be poked at: add a new entry, save, reload, and watch it appear in the inspector. That's the whole loop.

## Modules and Settings

### Loadout Editor
The Loadout Editor is the central workspace where the counter-strike-2-inventory-skin-knife-glove-dabemar Game Mod assembles a complete cosmetic setup for Counter-Strike 2.
- Assign a skin to each weapon slot, with the chosen finish carried into the equipped inventory view.
- Swap or clear a selection per slot without disturbing the rest of the loadout.
- Open the editor at any time to review current assignments and make targeted changes.
- Changes made here feed directly into the equipped overview and the persisted profile.

### Skin Preview Panel
The Skin Preview Panel shows how a selected finish looks on the weapon model before it is committed to the loadout.
- Cycle through available wear and finish variants for the weapon being previewed.
- Compare two candidate skins side by side to judge which fits the intended look.
- Apply the previewed skin to the loadout with a single confirmation action.
- Preview state is separate from the equipped state, so browsing does not overwrite existing choices.

### Knife and Glove Module
This module handles the melee and hand cosmetics that sit outside the weapon skin slots.
- Pick a knife model from the available options and equip it to the character loadout.
- Select a glove set independently of the knife choice.
- Swap knife or gloves while leaving weapon skins untouched, and vice versa.
- Confirm the equipped pair in the loadout view before entering play.

### Cosmetic Catalog Browser
The catalog is the discovery layer that feeds items into the editor and preview panels.
- Browse skins, knives and gloves grouped by category or weapon type.
- Filter the listing to narrow results to a specific design family or item class.
- Inspect an item's details, then send it to the preview panel or straight to the loadout.
- The filtered result set reflects the active criteria applied in the browser.

### Equipped Overview
The Equipped Overview consolidates everything currently active into one readable summary.
- See every equipped weapon skin, the selected knife and the chosen gloves in a single view.
- Spot empty or mismatched slots before starting a session.
- Jump from the overview back into the editor to correct a selection.
- The overview reflects the latest saved configuration each time it is opened.

### Loadout Profiles
Profiles let users keep more than one cosmetic configuration on hand and return to a preferred setup quickly.
- Save the current loadout as a named profile for later use.
- Reload a saved profile to restore its skins, knife and gloves in one action.
- Rename or remove profiles that are no longer needed.
- Profiles persist between sessions so choices do not have to be re-entered.

### Additional Settings
- Restore last loadout: reopen the inventory with the most recent selections already applied.
- Preview on equip: automatically show the model preview when a new item is assigned.
- Catalog sort order: control whether browsing lists items by category, weapon type or name.
- Confirmation prompts: require an extra step before replacing an equipped item.
- Interface scale: adjust the size of inventory panels and previews for different screen setups.

## Usage Scenarios

### Experimenting With a Full Cosmetic Loadout
**Goal:** Build a complete themed setup across weapons, knife and gloves before committing to it.
**Steps:**
1. Open the Loadout Editor and assign a finish to each weapon slot.
2. Switch to the Knife and Glove Module to pick a knife model and a matching glove set.
3. Open the Equipped Overview to review every slot together and spot any empty or mismatched entries.
4. Jump back into the editor to correct one weapon slot that doesn't fit the theme.
5. Save the finished setup as a named profile in Loadout Profiles.

**Expected result:** The user sees a consolidated overview of all equipped skins, the chosen knife and gloves, with the corrected slot updated, and a saved profile they can reload later.

### Comparing Candidate Skins Before Equipping
**Goal:** Decide between two finishes for a specific weapon without overwriting the current loadout.
**Steps:**
1. Use the Cosmetic Catalog Browser to filter the listing by weapon type and design family.
2. Send one candidate item to the Skin Preview Panel.
3. Cycle through available wear and finish variants and compare the two candidates side by side.
4. Apply the preferred skin to the loadout with a single confirmation action.
5. Return to the Equipped Overview to confirm the swap.

**Expected result:** The user sees the previewed weapon rendered with the selected finish, and the equipped overview now reflects the new skin while all other slots remain unchanged.

### Keeping Multiple Loadouts On Hand
**Goal:** Maintain several cosmetic configurations and switch between them quickly between sessions.
**Steps:**
1. Assemble a first setup in the Loadout Editor and save it as a named profile in Loadout Profiles.
2. Build a second, differently themed setup and save it under another profile name.
3. Reload the first profile to restore its skins, knife and gloves in one action.
4. Enable Restore last loadout in Additional Settings so the most recent selections reopen automatically.
5. Rename or remove a profile that is no longer needed.

**Expected result:** The user sees the restored loadout applied in the Equipped Overview, a managed list of named profiles, and the inventory reopening with their last selections already in place on the next session.

## Installation

Getting this mod into your game is a bit like smuggling a pristine karambit past a checkpoint—quick, quiet, and satisfying once it's done. Here's the ritual.

First, close down your game completely. A running session will lock files and turn a clean install into a headache, so shut it down properly before you touch anything.

Next, unpack the archive you downloaded into a temporary folder of your choosing. Inside you'll find a tidy set of mod files and a readme stub—leave that stub where it is, it knows its job.

Now locate your game's installation directory. If you're not sure where it lives, your launcher can usually point you there. Once inside, look for the mods folder. If it doesn't exist yet, create it manually—the mod won't make it for you, no matter how nicely you ask.

Drop the extracted files into that mods folder, keeping the internal folder structure exactly as it came. Nested folders are part of the deal; flattening them is the fastest way to break the load order.

Before booting up, take a moment to back up your existing configuration files. This mod plays nice with others, but a backup is the difference between a five-second fix and an evening spent reconfiguring.

Launch the game, head into the mod menu, and confirm the inventory pack shows up. The knives, gloves, and dabemar set should appear in your collection—if they don't, double-check that the files landed one level too deep or too shallow.

That's it. Load in, equip something sharp, and go make a statement.

## Compatibility

This little mod is built to slot neatly into the current Counter-Strike 2 ecosystem and is happiest running alongside setups that don't try to fight it for the same inventory hooks. If you're running other mods that also meddle with skin, knife, or glove data, expect the usual backstage negotiations — generally the last one loaded wins the argument, so load order is your friend. Older builds of the base game may not recognize every new field this mod expects, and in that case you may see missing textures or the occasional silent shrug instead of your favorite blades. Scripts and overlays that read inventory state without modifying it tend to coexist peacefully; anything that rewrites the same files will want a careful hand. When in doubt, test one change at a time, keep backups, and let the knives and gloves settle in a clean configuration before inviting other mods to the party.

## Credits

This little armory of knives, gloves, and skins didn't forge itself. The Dabemar inventory system stands on the shoulders of the modders, tinkerers, and late-night testers who kept the forge hot.

To the original creators of the Counter-Strike 2 item ecosystem: your work is the anvil everything else gets hammered on. Respect where it's due.

To the texture artists and model wranglers who refused to let a single seam misalign or a glove look flat — your obsession with finish marks is why every skin feels earned rather than spawned in.

To the testers who ran the same loadout a hundred times hunting for floating knives, clipping gloves, and inventory slots that ghosted — you're the reason the drop rates feel fair and the equips feel solid.

To everyone who reported a bug instead of quietly uninstalling — you're the QA department this project never officially hired, and it shows.

And to the players still grinding, trading, and flexing in matches: this inventory exists because you keep opening the crates. Keep the loadouts weird, keep the knives sharp.

Dabemar salutes you all. Now go get that knife.

## License

This mod is free to use, tweak, and build upon for your own personal enjoyment. Rip it apart, repaint it, reskin the knife, swap the gloves, bend the dabemar to your will—just don't turn around and sell it as your own work or lock it behind a paywall. If you release something that leans on this, give a nod back to the original project and share the love with the community. Credit where credit's due, chaos where chaos is fun. No warranties, no guarantees—if your inventory goes sideways, that's on the loadout, not the modder.