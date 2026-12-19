# Unlimited SaGa Patches & Mods v2.0.14

Biggy’s patches and mods for the North American PS2 release of *Unlimited SaGa* (`SLUS-20678`, PCSX2 CRC `82BD9123`). The Windows ISO patcher lets you choose which patch groups to apply. Optional PNACH files supply additional PCSX2 patches and cheats.

| Download | Includes |
| --- | --- |
| [v2.0.14 Windows ISO patcher](https://raw.githubusercontent.com/imbiggy/UnSaGa-Patches/main/hard-patches/Unlimited-SaGa-Patches-and-Mods-v2.0.14-Test.zip) | Patcher, README, compatibility notes, and source. |
| [PCSX2 PNACH companion v0.9.9.2](https://raw.githubusercontent.com/imbiggy/UnSaGa-Patches/main/soft-patches/Unlimited-SaGa-PNACH-Companion-v0.9.9.2.zip) | Optional soft patches and cheats. See the compatibility notes below. |
| [Make Guns Fun v7 beta](beta/Make-Guns-Fun/README.md) | Experimental gun crafting and specialist ammunition. |

## What's new since v2.0

- **Adventure UI / Weight Indicator** shows the last successful Fortuneteller reading beneath the highlighted chest's level. A failed roll clears that chest's reading.
- **Tablet Spell Help (Beta)** shows what the highlighted spell does and how far you've progressed toward learning it on the post-battle study screen.
- **Magic Tablets – Learned Spell Check** clears study progress for spells the displayed character already knows. It runs when you open Magic Tablets and when you switch characters with L1 or R1. Find it under **Bug Fix**.
- **Maharaja Sale Bonus (Beta)** adds 5% per Maharaja level to cash sales after the shop's bulk-sale bonus. Fashion on the same character counts as one extra level. The sale summary shows the percentage and final payout, and the character earns one Maharaja use per completed sale.
- **Weapons Balance** gives Roundhouse to the five elemental-support Bestial Staff variants in newly generated magic-shop stock.
- **Renames** adds the equipment type to Bilqis and Roadster names, such as Bilqis Axe and Roadster Bow. **Helper Text** clarifies Fashion, Parry, Deflect, and Block.
- The **patcher** groups UI and quality-of-life options on the left, with bug fixes, balances, and mods on the right. The README opens from the main window.

### Upgrading from v2.0

Close PCSX2 and open your existing patched NA ISO in the new patcher. Review the detected options, check any new features you want, and click **Apply Selection**. Restart PCSX2 and load a regular in-game memory card save.

## v2.0 highlights

- **Weapons Balance** groups the Bilqis and Roadster adjustments with revised Sword and Staff crafting abilities. Staff Block reaches a 36% base rate with the option enabled.
- **Helper Text** rewrites all 232 named player Art descriptions and updates equipment ability and Growth Panel help. In Adventure **Status → Ability Help**, use **L2/R2** to reach the Party and Enemy Status Effects pages.
- With **Battle UI** and **Helper Text** checked, Battle Action Help and the ally-target preview show the updated spell descriptions. The compact Battle Status view lists individual stat changes, such as `ST-` and `FI+`. An ellipsis indicates more entries in the full Status page.
- The patcher includes the equipment-screen compatibility fix for **Make Guns Fun v7**.
- v2.0 uses the same ISO changes as v1.4.6. The v2.0 patcher recognized the 256 v1.4.6 configurations.

## Included features

- **Battle UI.** Enemy HP, LP, rank, and estimated delay during target selection. Undiscovered enemy stats remain hidden. Above the reel, see the queued action, intended target, and pending delay.
- **Battle UI — Status and action help.** Square opens contextual Action, Status, and Battlefield info pages. R1 cycles the available pages. The Action page shows spell or targeting descriptions, the Status page separates effects with commas, and the Battlefield page lists elemental affinities. Green up and red down arrows can appear together beside ally portraits. Enemy targeting can show Phobia or Pacifist warnings. The Info bar and full R1 icon have updated positioning.
- **Adventure UI / Weight Indicator.** Press Square on the adventure map for the projected Growth Panel Baseline and its live monster, treasure, and battle contributions. Adventure Skill displays monster family and rank with discovery gating. Equipment shows loadout weight and martial art weight classes.
- **Scrapyards.** Thaao’s Scrapyard in Vaftom and Biggy’s Boompile in Wanda allow equipment scrapping and armor construction, subject to their existing town restrictions.
- **Renames.** Marcasite becomes Malachite. All 40 Bestial equipment names use the updated prefixes: Shucho (Carnelian), Koryu (Topaz), Byakko (Opal), Genbu (Jet), and Soryu (Lazuli). The names apply across Dagger, Sword, Axe, Staff, Spear, Armlet, Shield, and Mail. Gun names, balance adjustments, and the Copper Gun chest fix remain selectable.

The patcher supports stock NA ISOs and recognized earlier patch configurations. The Battle UI checkbox includes Battle Status.

## Hard patches

1. Close PCSX2 and back up your NA ISO.
2. Extract the hard-patch ZIP and launch `Unlimited-SaGa-Patches-and-Mods.exe`.
3. Choose **Open ISO**, review the detected patch selection, check the groups you want, and choose **Apply Selection**. The app edits the selected ISO in place. Clear every group and apply to restore a supported ISO to stock.
4. Start PCSX2 from a regular in-game memory card save. Disable matching PNACH groups from older packs before using the hard patch.

| Selector option | What it changes |
| --- | --- |
| **Battle UI** | Enemy stats, rank, estimated delay, queued action and target, control reminders, Action/Status/Battlefield pages, spells, buff and debuff arrows, and negative-panel warnings. |
| **Adventure UI / Weight Indicator** | Adventure controls, equipment weight, and Punch, Kick, and Throw classes. Also includes adventure monster info and the Square Info Baseline tracker. |
| **Weapons Balance** | Bilqis and Roadster weapon power, Sword and Staff ability templates, and the Staff Block rate. |
| **Character Balance** | Pharr’s starting maximum LP and Mordeus’s combat body weight. |
| **Helper Text** | Rewritten Art, equipment ability, and Growth Panel help, plus the two Status Effects pages. |
| **Tablet Spell Help (Beta)** | Spell effects and numeric progress during post-battle tablet study. |
| **Magic Tablets – Learned Spell Check** | Refreshes progress for spells the displayed character already knows. |
| **Maharaja Sale Bonus (Beta)** | Shows and applies a cash sale bonus based on Maharaja and Fashion. |
| **Copper Gun Drops** | Restores Copper Guns with Shoot and 40 durability to newly generated field chests. |
| **Renames** | Updates item, equipment, gun, and menu names. |
| **Scrapyards (Vaftom / Wanda)** | Adds one workshop in each town. |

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
> Use the documented [Make Guns Fun v7 beta](beta/Make-Guns-Fun/README.md) for playtesting. Earlier gun crafting and animation test PNACHs can overlap Battle UI scripts.

**Treasure Slime Drops - Experimental** can award Dragon Scale from Green and a Copper Gun from Red if both tablet rolls miss. Yellow uses the first tablet route. Keep a free inventory slot for items or a free reward slot for tablets. The hard patch’s Copper Gun option covers newly generated field chests.

## Earlier versions

[v2.0 patcher archive](hard-patches/Unlimited-SaGa-Patches-and-Mods-v2.0.zip) · [v1.2.1 patcher archive](hard-patches/Unlimited-SaGa-Patches-and-Mods-v1.2.1.zip) · [v1.2 patcher archive](hard-patches/Unlimited-SaGa-Patches-and-Mods-v1.2.zip) · [Public v1.1 release](https://github.com/imbiggy/UnSaGa-Patches/releases/tag/v1.1) · [v1.0.2 PNACH-only pack](https://github.com/imbiggy/UnSaGa-Patches/tree/4b262594f73b4a2f7987bc93f55557ce1f488d28).

Fan project by Biggy (`im_biggy`).
