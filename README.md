# Unlimited SaGa Patches & Mods v1.1

Biggy’s patches and mods for the North American PS2 release of *Unlimited SaGa* (`SLUS-20678`). v1.1 ships the Windows ISO patcher and the PCSX2 PNACH companion as separate downloads. Both use the v0.9.9.2 builds.

| Download | How it works |
| --- | --- |
| [Hard patches — Windows x64 ISO patcher](https://github.com/imbiggy/UnSaGa-Patches/raw/refs/heads/main/hard-patches/Unlimited-SaGa-Patches-and-Mods-v0.9.9.2.zip) | The executable applies or removes selected changes directly in a supported NA ISO. The ZIP includes the executable, its guide, and the source. |
| [Soft patches — PCSX2 test patches and cheats](https://github.com/imbiggy/UnSaGa-Patches/raw/refs/heads/main/soft-patches/Unlimited-SaGa-PNACH-Companion-v0.9.9.2.zip) | The PNACH companion loads its changes in PCSX2. It pairs with the v0.9.9.2 ISO patcher. |

## Hard patches

1. Close PCSX2 and back up your NA ISO.
2. Extract the hard-patch ZIP and launch `Unlimited-SaGa-Patches-and-Mods.exe` on Windows x64.
3. Choose **Open ISO**, review the detected patch selection, then choose **Apply Selection**. The app edits the selected ISO in place. Clear every group and apply to restore a supported ISO to stock.
4. Start PCSX2 from a regular in-game memory card save. Disable matching PNACH groups from older packs before using the hard patch.

| Selector option | What it changes |
| --- | --- |
| **Battle UI** | Enemy HP/LP and estimated delay during targeting, queued action and target above the reel, and a battle roster control reminder. Undiscovered enemy HP/LP stays hidden. |
| **Adventure UI / Weight Indicator** | Adventure button reminders, equipped weight, and Punch, Kick, and Throw weight classes. |
| **Weapon Balance** and **Character Balance** | Bilqis and Roadster weapon power, Pharr’s starting maximum LP, and Mordeus’s combat body weight. |
| **Copper Gun Drops** | Restores Copper Guns with Shoot and 40 durability to newly generated field chests. |
| **Renames** | Updates item, equipment, gun, and menu names, including Bestial gear. |
| **Biggy’s Scrapyard (Vaftom)** | Adds the workshop for scrapping equipment and building armor. |

## Soft patches and cheats

Use the companion with PCSX2 for the NA game (`SLUS-20678`, CRC `82BD9123`). Back up and replace any older files of the same name in the active PCSX2 folders.

| PNACH | Where it goes |
| --- | --- |
| [Patches PNACH](soft-patches/patches/SLUS-20678_82BD9123.pnach) | `patches/SLUS-20678_82BD9123.pnach` |
| [Cheats PNACH](soft-patches/cheats/SLUS-20678_82BD9123.pnach) | `cheats/SLUS-20678_82BD9123.pnach` |

1. Stop the game. Extract the soft-patch ZIP and copy each PNACH into its matching PCSX2 folder. The filenames are identical.
2. Open **Unlimited SaGa → Properties** and pick the options under **Patches** and **Cheats**. Check **Enable Cheats** to use the Cheats options.
3. After switching options, restart the game and load an in-game memory card save.

The Patches file includes the **Status Baseline Tracker** and **Chronos Delta**. Cheats include blacksmith options, Growth Panel gates and Base B, Treasure Slime loot, experimental spell learning, and a max-LP option for Pharr in an existing save. To keep Pharr’s new maximum, enable the option before a fresh battle and save in-game. You can turn it off afterward.

> [!WARNING]
> Before enabling **Treasure Slime Drops - Experimental**, disable **Treasure Slime - Always Tablet** and **Treasure Slime - Higher Tablet Levels (Requires Always Tablet)**. The loot rules conflict. To use the older rules, enable **Always Tablet** with optional **Higher Tablet Levels**.
>
> Use **Open Both Nested Gates** by itself or use either or both of the milder gate options. Choose at most one Base B override. Leave them both off for the normal base value.
>
> Keep the separate **Make Guns Fun** crafting and animation test PNACH files out of this setup. They overlap the Battle UI scripts.

**Treasure Slime Drops - Experimental** can award Dragon Scale from Green and a Copper Gun from Red if both tablet rolls miss. Yellow uses the first tablet route. Keep a free inventory slot for items or a free reward slot for tablets. The hard patch’s Copper Gun option covers newly generated **field chests**.

## Earlier PNACH packs

The [v1.0.2 PNACH-only pack](https://github.com/imbiggy/UnSaGa-Patches/tree/4b262594f73b4a2f7987bc93f55557ce1f488d28) is still available for the original setup. Use the files under `soft-patches/` for v1.1. Item renames, equipment weight, Vaftom’s scrapyard, Mordeus’s weight adjustment, and Copper Gun field-chest drops have moved to the ISO selector.

Fan project by Biggy (`im_biggy`).
