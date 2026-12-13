# Make Guns Fun — Beta (Status Overhaul, test build v7)

Guns are rare in Unlimited SaGa, but their upgrade options are extremely limited. This experimental mod gives existing guns branching crafting recipes and specialized ammunition: elemental attacks, status ailments and crowd control. The goal is to make guns interesting and useful without making them the automatic best weapon.

**[Download the v7 beta ZIP](https://github.com/imbiggy/UnSaGa-Patches/raw/refs/heads/main/beta/Make-Guns-Fun/Make_Guns_Fun_Status_Overhaul_Test-v7.zip)**

This is an optional side patch for the North American PS2 release (`SLUS-20678`, PCSX2 CRC `82BD9123`), not a new version of the main ISO patcher. It is a PCSX2 PNACH test build, not a finalized balance patch.

## Upgrade tree

![Make Guns Fun upgrade tree](Make_Guns_Fun_Upgrade_Tree.png)

The chart is labeled v6; v7 retains its recipes, stats, damage types, statuses, costs and targeting. The v7 changes are animation-only:

- **Black Eagle — Basilisk Shot:** NEB Blaster animation.
- **Atlas — A.P. Rounds:** Plasma Shower animation.

Every gun retains Shoot. Specialist ammo uses SKL-based damage and native status effects, subject to enemy resistance and immunity. Single-target special attacks cost 5 HP / 1 durability; all-target specials cost 20 HP / 2 durability. Upgrade existing guns only; crafting does not turn other weapon classes into guns.

## Installation / testing

1. Close PCSX2. Back up your normal memory-card save and existing `patches/SLUS-20678_82BD9123.pnach`.
2. Use a separate stock NA ISO for the beta. Extract the ZIP into the PCSX2 data directory so its `patches/SLUS-20678_82BD9123.pnach` is in the correct Patches folder. The ZIP uses the same filename as the regular patch file; keep a backup so you can switch back.
3. Open the game's Properties → Patches and enable **Make Guns Fun - Status Effect Overhaul (Test)**. Leave the unrelated **Chronos Delta - Member Reward** and **Magic Tablets - Norff Purify Menu Test** toggles disabled for isolated testing.
4. Disable other gun crafting and animation PNACHs. For isolated beta feedback, use the stock NA ISO and the v7 beta PNACH on its own. The [v2.0 ISO patcher](../../README.md) includes the fix for the equipment-screen freeze seen with Helper Text and v7.
5. Cold boot the game and load a regular in-game memory-card save. Do not load an old save state after changing patches. Use a separate test save for experimental equipment.

To return to the stable setup, disable the beta and restore your original PNACH and pre-beta save.

## Feedback wanted!

I'd love to hear how the guns feel in a real playthrough. Please [share your feedback in the dedicated beta playtest thread](https://github.com/imbiggy/UnSaGa-Patches/issues/1).

- Do the crafting recipes, previews and resulting gun stats and abilities match the chart?
- Do elemental/status attacks and enemy resistance behave as expected?
- Are the single-target and all-target costs, damage and utility balanced against existing weapons?
- Do the animations look right, especially Basilisk Shot and A.P. Rounds?
- Any crashes, incorrect targeting, missing abilities or issues after loading a normal save?

When reporting a problem, please include the beta build (v7), PCSX2 version, ISO region, other patches enabled, gun and ability used, steps to reproduce, and a screenshot or clip if possible. This is a beta; feedback will help me tune the final version.

Mod by Biggy (`im_biggy`).
