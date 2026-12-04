# Unlimited SaGa Patches & Mods v1.2

Biggy’s patches and mods for the North American PS2 release of *Unlimited SaGa* (`SLUS-20678`, PCSX2 CRC `82BD9123`). Public release v1.2 includes the latest v1.0.10 ISO patcher with selectable Battle Status (Beta), the standard v1.0 ISO patcher, and the optional PNACH companion.

| Download | Includes |
| --- | --- |
| [Latest hard patches (v1.0.10, Battle Status Beta)](https://github.com/imbiggy/UnSaGa-Patches/raw/refs/heads/main/hard-patches/Unlimited-SaGa-Patches-and-Mods-v1.0.10-Battle-Status-Beta.zip) | Windows x64 executable, guide, and source. Select Battle Status (Beta) in the ISO selector to test its extra battle features. |
| [Standard hard patches (v1.0)](https://github.com/imbiggy/UnSaGa-Patches/raw/refs/heads/main/hard-patches/Unlimited-SaGa-Patches-and-Mods-v1.0.zip) | Windows x64 executable, guide, and source from the standard edition. |
| [Soft patches and cheats (v0.9.9.2 companion)](https://github.com/imbiggy/UnSaGa-Patches/raw/refs/heads/main/soft-patches/Unlimited-SaGa-PNACH-Companion-v0.9.9.2.zip) | Optional PCSX2 PNACHs from the earlier build. Read the compatibility notes below when using the new ISO patcher. |

## What’s new in v1.2

- **Battle UI.** Enemy HP, LP, rank, and estimated delay during target selection. Undiscovered enemy stats remain hidden. Above the reel, see the queued action, intended target, and pending delay.
- **Battle Status (Beta).** Square opens contextual Action, Status, and Battlefield info pages. R1 cycles the available pages. The Action page shows spell or targeting descriptions, the Status page separates effects with commas, and the Battlefield page lists elemental affinities. Green up and red down arrows can appear together beside ally portraits. Enemy targeting can show Phobia or Pacifist warnings. The Info bar and full R1 icon have updated positioning.
- **Adventure UI / Weight Indicator.** Press Square on the adventure map for the projected Growth Panel Baseline and its live monster, treasure, and battle contributions. Adventure Skill displays monster family and rank with discovery gating. Equipment shows loadout weight and martial art weight classes.
- **Scrapyards.** Thaao’s Scrapyard in Vaftom and Biggy’s Boompile in Wanda allow equipment scrapping and armor construction, subject to their existing town restrictions.
- **Renames.** Marcasite becomes Malachite. Revised Bestial equipment and armlet names include Shucho, Koryu, Byakko, Genbu, and Soryu. Gun names, balance adjustments, and the Copper Gun chest fix remain selectable.

These additions are in the latest v1.0.10 build. Battle Status remains a selectable beta feature.

## Hard patches

1. Close PCSX2 and back up your NA ISO.
2. Extract the hard-patch ZIP. Launch `Unlimited-SaGa-Patches-and-Mods-Battle-Status-Beta.exe` for the latest build, or `Unlimited-SaGa-Patches-and-Mods.exe` for the standard edition.
3. Choose **Open ISO**, review the detected patch selection, check the groups you want, and choose **Apply Selection**. The app edits the selected ISO in place. Clear every group and apply to restore a supported ISO to stock.
4. Start PCSX2 from a regular in-game memory card save. Disable matching PNACH groups from older packs before using the hard patch.

| Selector option | What it changes |
| --- | --- |
| **Battle UI** | Enemy stats, estimated delay, queued action and target, and battle control reminders. |
| **Adventure UI / Weight Indicator** | Adventure controls, equipment weight, and Punch, Kick, and Throw classes. The latest build also adds adventure monster info and the Square Info Baseline tracker. |
| **Battle Status (Beta)** | In the latest build, adds battle detail pages, buff and debuff arrows, spell descriptions, and negative-panel warnings. Enable **Battle UI** alongside it for the full layout. |
| **Weapon Balance** and **Character Balance** | Bilqis and Roadster weapon power, Pharr’s starting maximum LP, and Mordeus’s combat body weight. |
| **Copper Gun Drops** | Restores Copper Guns with Shoot and 40 durability to newly generated field chests. |
| **Renames** | Updates item, equipment, gun, and menu names. |
| **Scrapyards (Vaftom / Wanda)** | Latest build adds one workshop in each town. The standard edition includes Biggy’s Scrapyard in Vaftom. |

## Soft patches and cheats

The v0.9.9.2 companion uses the NA game’s matching PCSX2 files (`SLUS-20678`, CRC `82BD9123`).

> [!IMPORTANT]
> For the latest hard patch, use the built-in **Adventure UI / Weight Indicator** Baseline tracker by pressing Square on the adventure map. Leave the companion’s older **Status Menu - Static Baseline Preview** toggle disabled. The older PNACH predates the revised ISO layout.

| PNACH | Where it goes |
| --- | --- |
| [Patches PNACH](soft-patches/patches/SLUS-20678_82BD9123.pnach) | `patches/SLUS-20678_82BD9123.pnach` |
| [Cheats PNACH](soft-patches/cheats/SLUS-20678_82BD9123.pnach) | `cheats/SLUS-20678_82BD9123.pnach` |

1. Stop the game. Back up older files and copy the new PNACHs into their matching PCSX2 folders. The filenames are identical.
2. Open **Unlimited SaGa → Properties** and pick the options under **Patches** and **Cheats**. Check **Enable Cheats** to use the Cheats options.
3. Restart the game and load an in-game memory card save after switching options.

The companion includes Chronos Delta and optional blacksmith, Growth Panel, Treasure Slime, experimental spell-learning, and Pharr max-LP cheats. To keep Pharr’s maximum LP change in an existing save, enable the option before a fresh battle and save in-game. You can turn it off afterward.

> [!WARNING]
> Before enabling **Treasure Slime Drops - Experimental**, disable **Treasure Slime - Always Tablet** and **Treasure Slime - Higher Tablet Levels (Requires Always Tablet)**. The loot rules conflict.
>
> Use **Open Both Nested Gates** by itself or use either or both of the milder gate options. Choose at most one Base B override. Leave them both off for the normal Base B value.
>
> Keep the separate **Make Guns Fun** crafting and animation test PNACH files out of this setup. They overlap the Battle UI scripts.

**Treasure Slime Drops - Experimental** can award Dragon Scale from Green and a Copper Gun from Red if both tablet rolls miss. Yellow uses the first tablet route. Keep a free inventory slot for items or a free reward slot for tablets. The hard patch’s Copper Gun option covers newly generated field chests.

## Earlier versions

[Public v1.1 release](https://github.com/imbiggy/UnSaGa-Patches/releases/tag/v1.1) · [v1.0.2 PNACH-only pack](https://github.com/imbiggy/UnSaGa-Patches/tree/4b262594f73b4a2f7987bc93f55557ce1f488d28).

Fan project by Biggy (`im_biggy`).
