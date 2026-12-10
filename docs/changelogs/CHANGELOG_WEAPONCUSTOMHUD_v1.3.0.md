# WeaponCustomHUD 1.3.0 Changelog

## Overview

Version `1.3.0` updates WeaponCustomHUD for Hytale Update 8 (`0.8.x`). It replaces the global scheduler that Update 8 removed and embeds EnsCore `1.3.0`. Presets, item blocks and JSON interactions are unchanged. Built against the `0.8.0` release.

## Changed

### Scheduled Tasks

Update 8 removed `HytaleServer.SCHEDULED_EXECUTOR`. The asset-refresh debounce now uses the plugin's own `TaskRegistry`, which cancels it when the plugin shuts down.

The old executor was a single thread, so two asset refreshes could never overlap. Task registry tasks run on separate threads, so a run lock in `WCHud` keeps the old one-at-a-time behaviour.

### Versions and Manifest

Updated WeaponCustomHUD to `1.3.0`, the supported server range from `>=0.7.0 <0.8.0` to `>=0.8.0 <0.9.0`, and the embedded EnsCore library to `1.3.0`.

The new server range matches every `0.8.x` release and excludes `0.7.x`.

## Compatibility Notes

- Requires Hytale Server `>=0.8.0 <0.9.0` and Java `25`. This version does not run on `0.7.x`; keep `1.2.0` for Update 7 servers.
- WeaponCustomHUD `1.2.0` is refused by an `0.8` server, because its manifest declares `ServerVersion` `<0.8.0`.
- HyGuns Plugin `8.0.0` requires `EnsoX:WeaponCustomHUD` `>=1.3.0`. Install or update WeaponCustomHUD before or together with HyGuns Plugin.
- EnsCore `1.3.0` is embedded and does not need to be installed separately.
- Existing presets, `WeaponCustomHUD` item blocks and HUD interactions need no changes.
- Custom keybinds (Update 8's Server Input Actions) are not used by this version.

## Short Version

- Updated WeaponCustomHUD for Hytale Update 8 (`0.8.x`) and EnsCore `1.3.0`.
- Moved the asset-refresh debounce to the plugin's `TaskRegistry`.
- Kept asset refreshes one at a time with a run lock.
- Changed the manifest `ServerVersion` to `>=0.8.0 <0.9.0`.
