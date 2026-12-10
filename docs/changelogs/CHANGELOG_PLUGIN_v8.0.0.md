# HyGuns Plugin 8.0.0 Changelog

## Overview

Version `8.0.0` ports HyGuns Plugin to Hytale Update 8 (`0.8.x`) and includes seven fixes (see Fixed). It replaces the server APIs that Update 8 removed or moved: the global scheduler, the `NPCEntity` component and the `UpdateInteractions` max-id argument. The port itself changes no gameplay. Built against the `0.8.0` release.

## Changed

### Scheduled Tasks

Update 8 removed `HytaleServer.SCHEDULED_EXECUTOR`. The four delayed HyGuns tasks now use the plugin's own `TaskRegistry` (`getTaskRegistry()`):

- the asset refresh debounce (`HygunsPluginMain`)
- the inventory-ready retry and the post-join HUD resync (`PlayerEvents`)
- the radial menu pointer return (`RadialMenu`)

The plugin's registry cancels pending tasks automatically when the plugin shuts down. Tasks now run on virtual threads instead of one shared scheduler thread, but each task does the same work as before. That thread is still not a world thread, and the player tasks still hand world work to `World.execute(...)`. Asset refreshes still run one at a time: a lock now does what the single scheduler thread used to do implicitly.

### NPC Component

Update 8 moved NPC data from `NPCEntity` to `NPCComponent`. `NpcAmmoResolver`, `NpcWeaponRuntimeLifecycleSystem` and `WeaponInteractionContext` now look up `NPCComponent`.

`WeaponInteractionContext.npc()` now returns `NPCComponent` instead of `NPCEntity`.

### Interaction Packets

`UpdateInteractions` lost its max-id argument. `ParticleColorVariantService` now builds the coloured particle variant packet with the two-argument constructor.

### Versions and Dependencies

Updated HyGuns Plugin to `8.0.0`, the supported server range to `>=0.8.0 <0.9.0`, the required WeaponCustomHUD version to `>=1.3.0`, and the embedded EnsCore library to `1.3.0`.

The new server range matches every `0.8.x` release and excludes `0.7.x`.

## Fixed

- Fixed the build against Update 8, where `HytaleServer.SCHEDULED_EXECUTOR` no longer exists.
- Fixed NPC gunners silently losing their weapon runtime, ammo resolution and fire interactions on Update 8. The old `NPCEntity` lookups still compiled, but NPCs no longer carry that component, so they matched nothing.
- Fixed the coloured particle variant packet for the new two-argument `UpdateInteractions` constructor.
- Fixed a reloaded weapon coming back empty if it was put in a chest or dropped before its next shot. The reload system filled the magazine but never saved it to the item, because held weapons are only saved when they fire, change slot or the player leaves. `ReloadInteraction` now saves the loaded ammo to the held weapon when its interaction chain ends.
- Fixed a `NullPointerException` while building attachment slots when a weapon names an attachment type that is not in `AttachmentTypes` (removed, misspelled or differently cased). The slot now uses the type key as its name and has no description. Which attachments fit the slot is unchanged.
- Fixed packet handlers of players who left being kept until a restart. `ParticleColorVariantService` now drops handlers that are no longer active.
- Fixed an asset refresh running during shutdown or skipping generated assets. Queued refreshes are skipped once shutdown starts, and a replacement refresh request preserves any pending rebuild of the generated ammo boxes and piles.
- Fixed the ammo wheel pointer updating off the world thread. `RadialMenu`'s delayed pointer return now hops to the world thread that owns the page before touching its state.
- Fixed shell-by-shell Trench Gun reloads. The Trench Gun reloads one shell at a time and saves the loaded ammo when the full reload finishes.
- Fixed the spelling of the Wildcard attachment description. It now reads "Accepts any attachment that is not disabled for the Wildcard slot."

## Compatibility Notes

- Requires Hytale Server `>=0.8.0 <0.9.0` and Java `25`. This version does not run on `0.7.x`; keep `7.0.0` for Update 7 servers.
- Requires the separate `EnsoX:WeaponCustomHUD` plugin `>=1.3.0`. WeaponCustomHUD `1.2.0` does not load on Update 8.
- EnsCore `1.3.0` is embedded and does not need to be installed separately.
- HyGuns Plugin and the HyGuns content pack should both be updated to `8.0.0`.
- Weapon, ammo and attachment JSON settings are unchanged.
- Addons that call `WeaponInteractionContext.npc()` must be rebuilt against `8.0.0`, because its return type changed.
- Addons and plugins that used `HytaleServer.SCHEDULED_EXECUTOR` or `NPCEntity` lookups need the same changes as the plugin. See the [Migration Guide v7.x -> v8.0.0](../migrations/MIGRATION_GUIDE_v8.0.0.md).
- Update 8 makes NPCs stagger when hit (`HitInterruptEnabled` in `Template_Intelligent`). If NPC gunners get stun-locked, set it to `false` in their roles. This is a balance decision and is not part of this version.

## Short Version

- Updated HyGuns Plugin for Hytale Update 8 (`0.8.x`), WeaponCustomHUD `1.3.0` and EnsCore `1.3.0`.
- Moved scheduled tasks to the plugin's `TaskRegistry`.
- Fixed NPC gunners for the new `NPCComponent`.
- Fixed the particle colour variant packet for the new `UpdateInteractions` constructor.
- Fixed reloaded ammo not being saved before the weapon's next shot.
- Fixed packet handlers of players who left being kept until a restart.
- Fixed an asset refresh running during shutdown or skipping generated assets.
- Fixed the ammo wheel pointer updating off the world thread.
- Fixed shell-by-shell Trench Gun reloads.
- Fixed a crash on weapons that name a missing attachment type.
- Fixed the spelling of the Wildcard attachment description.
