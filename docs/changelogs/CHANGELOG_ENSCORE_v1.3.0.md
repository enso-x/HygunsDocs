# EnsCore 1.3.0 Changelog

## Overview

Version `1.3.0` updates EnsCore for Hytale Update 8 (`0.8.x`). It replaces the global scheduler that Update 8 removed. Built against the `0.8.0` release.

## Changed

### Scheduled Tasks

Update 8 removed `HytaleServer.SCHEDULED_EXECUTOR`. The HUD auto-tick in `HudLifecycleCoordinator` now uses the server's `TaskRegistry` (`HytaleServer.get().getTaskRegistry()`). `shutdown()` still cancels the task.

### Versions

Updated EnsCore to `1.3.0`.

## Compatibility Notes

- EnsCore is a library. It is embedded in HyGuns Plugin `8.0.0` and WeaponCustomHUD `1.3.0` and does not need to be installed separately.
- Plugins that embed EnsCore should move to `1.3.0` for Update 8. EnsCore `1.2.0` still calls the removed scheduler.
- No other EnsCore API changed in this version.

## Short Version

- Updated EnsCore for Hytale Update 8 (`0.8.x`).
- Moved the HUD auto-tick to the server's `TaskRegistry`.
