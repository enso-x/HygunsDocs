# Hyguns 8.0.0 Changelog

## Overview

Version `8.0.0` updates the HyGuns content pack for Hytale Update 8 (`0.8.x`) and HyGuns Plugin `8.0.0`. Tin, Lead and Titanium ore generation moved to Update 8's new WorldGen asset format, and a number of content bugs are fixed (see Fixed). It also adds the Scrap Pistol and Prokop's AK-74M animations, makes gun parts move in first person, and gives the M4A1-S and AK-47 the AK-74M reload.

## Added

### Scrap Pistol

Added the Scrap Pistol with:

- its own first- and third-person animation set (`Scrap_Pistol_Animations`, clips under `Main_Handed/ScrapPistol`), model, hold and item icon by Prokop
- a 5-round magazine and a 3 s reload, matching the reload interaction and the reload clip
- 8 damage per shot, Scale `0.6`
- the Glock 18 fire, reload and equip sounds
- a recipe at the base Gunsmith tier (3 iron bars, 2 copper bars, 1 Boom Powder)

Aim-shoot works like the other pistols. The HUD and the attachment screen still use the USP-S images.

### Names and Descriptions

- The seven HyGuns enemy roles have display names (for example Sandswept Skeleton Soldier, Feran Longtooth, Outlander Unsworn and Burnt Skeleton Knight).
- Ores, ingots, the repair kit and every attachment have descriptions.

## Changed

### Ore Generation

Update 8 no longer reads `Server/World/Default` or `Server/WorldGenOverlays`. Its cave generator now loads cave types, cave nodes and block masks as assets, and each cave type adds itself to the zones' cave configurations. The 20 old Tin, Lead and Titanium ore files (ten ore-and-zone pairs, two files each) were converted into 30 files in that format, under `Server/WorldGen/CaveTypes`, `CaveNodes` and `BlockMasks` (each in `HyGuns/Ores`): for each ore and zone, a cave type, the vein shape and the rocks it may replace. No vanilla file is overridden.

- Same zones as before: Tin in Zones 0 (oceans) to 3, Lead in Zones 1 to 3, Titanium in Zones 1, 3 and 4.
- Every number is unchanged (density, vein sizes, heights and the rocks each ore may replace), except that the unused third Tin placement weight (`0.1`) is removed.
- HyGuns ores appear in newly generated chunks. Chunks that already exist are not changed.

### Weapon Animations and Models (by Prokop)

Prokop (`pav_prokop`) contributed the AK-74M and Scrap Pistol animations and models and helped with other changes to both weapons.

- AK-74M: uses Prokop's animation set. The reload now plays its own `Reload` animation from `AK74M_Animations` (`Reload_AK_FPS`, speed `1.5`) instead of the shared rifle gesture, with updated shoot, aim-shoot and walk animations and a reworked `AK74M.blockymodel`. These are early versions; Prokop is still refining them.
- AK-47: shares the AK-74M animation set (`PlayerAnimationsId` is now `AK74M_Animations`), and its aim clips were repointed to the shared AK series files. Scale `1.2` -> `1.1`, and the model is touched up.
- Removed the old `Dual_Handed/AK47` and `Dual_Handed/AK74M` aim clips. The AK-47 aim references now point at the shared AK series clips, and nothing references the old ones.

### Third-Person Clips and Gun Parts

A gun model's parts follow the third-person clip, in first person too, and an animation entry ends when its third-person clip ends. So the third-person clips now carry the gun-part tracks, and each reload's third-person clip is as long as its first-person reload.

- AK-74M and AK-47: the 180-frame AK third-person reload carries the weapon tracks (`BOLT`, `MAGAZINE`, `MAGAZINE_HAND`, `MAG_RELEASE`). Standing and moving shots use `Shoot_AK_ThirdPerson` and `AimShoot_AK_ThirdPerson`.
- Scrap Pistol: the third-person reload carries the slide track. Its third-person shooting clips carry the slide, trigger and hammer tracks. The crouch walks use Prokop's own crouch clips.
- Five-seveN and USP-S: `slide` -> `Slide`, `mag` -> `Magazine`. Barret .50 Cal: `barrel` -> `Barrel`, `muzzle_brake` -> `MuzzleBrake`. Done in every model variant, so the shared clips move these parts. Only the names changed.
- AK-47: plays the AK-74M reload. Its parts carry the names that reload moves (`BOLT`, `MAGAZINE` with the pivot moved to the back top of the magazine as on the AK-74M, and a `MAGAZINE_HAND` copy for the fresh magazine) in all four models. On this model the magazine release is part of the trigger guard, so it stays still.
- M4A1-S: plays the AK-74M reload with the AK-47 reload sound (`AK47_Reload`) and the AK-74M timing (reload time `2.5` s -> `2.43` s). New `MAGAZINE`, `MAGAZINE_HAND` and `BOLT` parts in all four models; the resting shape is unchanged.

Gun parts (bolts, magazines, slides) now move in first person on the AK-74M, AK-47, M4A1-S, Scrap Pistol, Five-seveN, USP-S and Barret .50 Cal, and reloads play to the end.

### Damage

- `Frag_Explode` explosion damage `700` -> `50`. The 7-block radius is unchanged.
- Trench Gun pellet damage `10` -> `8` (9 pellets, `90` -> `72` for a full hit).

### Platform and Manifest

Updated the pack and server compatibility to `8.0.0` / `>=0.8.0 <0.9.0` and raised the HyGuns Plugin dependency to `>=8.0.0`. An `0.8` server logs a SEVERE warning for the old `0.7` range. The new range accepts every `0.8.x` release.

### Cleanup

- Removed the duplicate Mac-10 sound events in `Server/Audio/SoundEvents/P90/Mac10` (the ones in `SoundEvents/Mac10` stay), two leftover `- Copy` Trench Gun clips, and the unused `BBT_T_I`, `BBT_T_II`, `BBT_T_III` and `Magazine_Test` icons.
- Removed three unused Spray Can `InteractionVars` entries that pointed at ids no file defines. Nothing read them, so the Spray Can behaves the same.

## Fixed

- Fixed grenades never being used up. `Frag_Throw` removed an item called `Frag`, but the grenade is `Weapon_Frag`. It now removes one `Weapon_Frag` before the grenade spawns, as vanilla's bomb throw does, so a throw with no grenade left does nothing.
- Fixed the goblin flamethrower and the spray can burning targets through walls. Their shared flame selector skipped the line-of-sight test (`TestLineOfSight` was `false`); it now runs it. The flame reach and the flame particles are unchanged.
- Fixed the Trench Gun's movement animations. Walking played at speed `0`, so the walk pose froze. The third-person backward walk used the first-person clip, and the first-person crouched backward walk used the forward clip. Each now uses its own clip.
- Fixed guided bullets (scout ammo and guidance blocks) setting targets on fire. Their projectile config carried a burn branch copied from incendiary ammo, behind an effect check with an empty effect id. The branch is removed. Incendiary ammo still burns through its own hit interactions.
- Fixed the missing reload animations on the Glock 18, Five-seveN, USP-S and Desert Eagle. The four pistol reloads (and three NPC ammo gates) named the animation sets `Glock18`, `FiveSeven`, `USPS` and `DesertEagle`, which `7.1.0` renamed to `<Gun>_Animations`. Each now names the gun's own set, the same id as its `PlayerAnimationsId`.
- Fixed the Thompson reload playing the empty-gun sounds. It now plays `Thompson_Reload`, as the other guns do.
- Fixed Tin ore placement listing three weights (`[99, 1, 0.1]`) beside two child nodes. Update 8's cave loader rejects a node whose weights and children differ in length, so Tin placement did not load. The two real weights are unchanged.
- Fixed the GunPvP Assault Rifle failing to load. Since `6.1.0` its two first-person aim animations pointed at `Dual_Handed/Assault_Rifle/`, but the files are in `Dual_Handed/Assault_Rifle_Animations/`, so every server start logged two SEVERE errors.

## Compatibility Notes

- Requires Hytale Server `>=0.8.0 <0.9.0`. This version does not run on `0.7.x`; keep `7.1.0` for Update 7 servers.
- Requires HyGuns Plugin `>=8.0.0`.
- HyGuns Plugin embeds EnsCore `1.3.0` and requires a separate installation of WeaponCustomHUD `1.3.0` or later.
- For custom weapons, put the gun-part tracks into the `ThirdPerson` (and `ThirdPersonMoving`) clip and keep it at least as long as the `FirstPerson` clip. Otherwise the parts stay still in first person, or the animation is cut short.
- Part names are matched case-sensitively. Custom models that play the shared HyGuns clips need the part names listed above (`Slide`, `Magazine`, `Barrel`, `MuzzleBrake`, `BOLT`, `MAGAZINE`, `MAGAZINE_HAND`).
- Custom reloads must name an existing animation set in `ItemPlayerAnimationsId`. The old pistol set ids `Glock18`, `FiveSeven`, `USPS` and `DesertEagle` no longer exist.
- Packs that add their own ores have to move them to the `Server/WorldGen` asset format. See the [Migration Guide v7.x -> v8.0.0](../migrations/MIGRATION_GUIDE_v8.0.0.md).
- Worlds built with the newer `HytaleGenerator` (portal instances, for example) do not use cave types, so they get no HyGuns ore. Normal worlds are not affected.
- Where a HyGuns ore vein crosses a vanilla vein, the one that runs first takes the rock. Ores only replace plain rock, so this affects a few blocks at most.
- Update 8 makes NPCs stagger when hit. If the seven gunner roles get stun-locked, set `HitInterruptEnabled` to `false` in them. This is a balance decision and is not part of this version.

## Short Version

- Updated the pack for Hytale Update 8 (`0.8.x`) and HyGuns Plugin `8.0.0`.
- Moved Tin, Lead and Titanium ore generation to Update 8's WorldGen assets, with the same zones and numbers (except the unused third Tin placement weight, `0.1`, which is removed).
- Added the Scrap Pistol with its own first- and third-person animations, adjusted model and hold, and item icon by Prokop. It holds 5 rounds, reloads in 3 s and uses the Glock 18 sounds.
- The AK-74M uses Prokop's animation set: a new reload, updated shoot, aim-shoot and walk animations and a reworked model. These are early versions: Prokop is still refining them.
- The AK-47 shares the AK-74M animations, with a smaller scale (`1.2` -> `1.1`) and a model touch-up by Prokop.
- Gun parts (bolts, magazines, slides) move in first person on the AK-74M, AK-47, M4A1-S, Scrap Pistol, Five-seveN, USP-S and Barret .50 Cal, and reloads play to the end.
- The M4A1-S and AK-47 play the AK-74M reload.
- HyGuns enemies have names, and ores, ingots, the repair kit and attachments have descriptions.
- Grenades are used up when thrown.
- Flames no longer go through walls.
- Trench Gun walk animations play properly.
- Guided bullets no longer set targets on fire.
- Pistol reloads play their reload animation again.
- The Thompson plays its reload sound when reloading.
- Tin ore placement lists one weight per vein type.
- Fixed the Assault Rifle animation set pointing at a missing folder, which stopped the GunPvP Assault Rifle from loading (two SEVERE errors at every server start since `6.1.0`).
- Frag grenades deal 50 explosion damage instead of 700.
- Trench Gun pellets deal 8 damage instead of 10.
- Removed duplicate Mac-10 sound events, three unused Spray Can references and leftover copy and test files.
