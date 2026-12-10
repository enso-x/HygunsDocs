# Troubleshooting Boot Errors

This page lists the server log lines you get when a HyGuns install or pack is set up wrong, what causes them, and how to fix them.

The examples are from Hytale Server `0.8.0` with HyGuns Plugin `8.0.0` and WeaponCustomHUD `1.3.0`. Paths and item ids are shortened.

For HUD problems in game (missing icons, states, cooldowns), see [WeaponCustomHUD Troubleshooting](https://github.com/enso-x/HygunsDocs/wiki/WeaponCustomHUD#troubleshooting).

## Quick Check

A healthy boot has all of these:

```text
[HygunsPluginMain] Hello from thescar:HygunsPlugin version 8.0.0
[AssetModule|P] Loaded pack: <Group>:<Name> from <your pack>
[GunRegistry] GunRegistry loaded N item settings
[HytaleServer] Universe ready!
```

If `GunRegistry loaded N` did not go up by the number of weapons in your pack, one of your weapons was not read. See [Weapon loads as a normal item](#weapon-loads-as-a-normal-item).

## Server Stops: WeaponCustomHUD Missing

```text
SEVERE [PluginManager] Failed to load 'thescar:HygunsPlugin' because the dependency 'EnsoX:WeaponCustomHUD' could not be found!
SEVERE [AssetModule|P] Failed to calculate asset pack load order! Missing required dependencies:
  Example:MinimalPack requires: [EnsoX:WeaponCustomHUD]
  thescar:HygunsPlugin requires: [EnsoX:WeaponCustomHUD]
SEVERE [HytaleServer] Asset validation FAILED with 1 reason(s):
client.disconnection.shutdownReason.loadOrder.missingDependency
[HytaleServer] Shutdown triggered!!!
```

Cause:
- `WeaponCustomHUD-1.3.0.jar` is not in the `mods` folder. HyGuns Plugin requires it

Fix:
- install WeaponCustomHUD `>=1.3.0` next to HyGuns Plugin. See [Install and Requirements](./INSTALL.md)

The same `Missing required dependencies` block appears for any dependency in a `manifest.json` that is not installed, for example a pack that depends on `TheScar:HyGuns` without the HyGuns content pack.

## Pack or Plugin Targets Another Server Version

```text
WARN   [AssetModule|P] Plugin 'Example:MinimalPack' targets server version range '>=0.7.0 <0.8.0' which does not match the running server version '0.8.0'. You may encounter issues, please check for plugin updates.
SEVERE [AssetModule|P] One or more asset packs are targeting an older server version. It is recommended to update these plugins to ensure compatibility.
```

For a plugin jar the same lines come from `[PluginManager]`, ending with `One or more plugins are targeting a different server version`.

Cause:
- the `ServerVersion` in `manifest.json` does not include the running server version. Here the pack still has the Update 7 range

What happens:
- the server still loads the pack or plugin. Nothing is refused, but the pack was not made for this server

Fix:
- for packs, set `"ServerVersion": ">=0.8.0 <0.9.0"` and check the [Migration Guide v7.x -> v8.0.0](./migrations/MIGRATION_GUIDE_v8.0.0.md)
- for HyGuns Plugin or WeaponCustomHUD, install the version that matches the server. See the version table in [Install and Requirements](./INSTALL.md#versions)

## Missing Animation Clip

```text
SEVERE [AssetStore|ItemPlayerAnimations] Failed to decode asset: *Weapon_Minimal_Rifle_PlayerAnimationsId, null, Failed to validate asset!
Id: *Weapon_Minimal_Rifle_PlayerAnimationsId
Key: Animations.Shoot.FirstPerson
Results:
	FAIL: Common Asset 'Characters/Animations/Items/Dual_Handed/MinimalRifle/Shoot_FPS.blockyanim' doesn't exist!
Key: Animations.Shoot.ThirdPerson
Results:
	FAIL: Common Asset 'Characters/Animations/Items/Dual_Handed/MinimalRifle/Shoot.blockyanim' doesn't exist!
WARN   [AssetStore|ItemPlayerAnimations] Removing child asset '*Weapon_Minimal_Rifle_PlayerAnimationsId' of removed asset '*Weapon_Minimal_Rifle_PlayerAnimationsId'
```

Cause:
- an animation entry in `PlayerAnimationsId` points to a `.blockyanim` file that is not in any loaded pack. The path is relative to `Common/`
- or the clip lives in another pack (for example the HyGuns content pack) that is not installed or not declared as a dependency

What happens:
- Hytale drops the whole animation set of that weapon, not only the broken entry

Fix:
- check the path and the file name case under `Common/Characters/Animations/...`
- if the clip comes from the HyGuns content pack, install it and add `TheScar:HyGuns` `>=8.0.0` to your dependencies

## Weapon Loads as a Normal Item

There is no error line for this. The item appears in game, but HyGuns has no gun settings for it, and `GunRegistry loaded N item settings` does not count it.

Cause:
- HyGuns found no settings in the item. It reads only `HyGuns.WeaponSettings`. Weapons written for `3.6.x` use `HyGuns.Settings`, which is not read any more
- or `HyGuns.WeaponSettings` is empty, not an object, or the file is not valid JSON
- or the item file is not under `Server/Item/Items/` in the pack

Fix:
- rename `HyGuns.Settings` to `HyGuns.WeaponSettings`
- in ammo, rename `SettingsOverrides` to `SettingsModifiers` and use operation values. See [Weapon Settings Modifiers](https://github.com/enso-x/HygunsDocs/wiki/JSON-Assets-guide#weapon-settings-modifiers)
- compare your file with [`examples/MinimalPack`](../examples/MinimalPack)

## Unknown Attachment Type

There is no error line for this either. Since `8.0.0` a weapon whose `AttachmentsDefinition` names an attachment type that is not in `Server/HyGuns/AttachmentTypes` (removed, misspelled or differently cased) still loads. The slot uses the type key as its name and has no description.

Fix:
- check the type name against the files in `Server/HyGuns/AttachmentTypes`, including case
- `7.x` crashed with a `NullPointerException` while building the attachment slots in this case

More: [Attachments Guide](https://github.com/enso-x/HygunsDocs/wiki/HyGuns-Attachments-Guide).

## HyGuns Registry Warnings

HyGuns logs these when it cannot read part of its content. Each one names the file or the error. The content it could read still loads.

| Log line | Cause | Fix |
|---|---|---|
| `Invalid attachment type json in <file>: <error>` | the attachment type file is not valid JSON | fix the JSON |
| `Attachment type has no Type: <file>` | the attachment type file has no `Type` field | add `Type` |
| `Invalid combat state json in <file>: <error>` | the combat state file is not valid JSON | fix the JSON |
| `Combat state has no Id: <file>` | the combat state file has no `Id` (or `State`, `Type`) field | add `Id` |
| `Failed to resolve projectile config: <id> (falling back to default)` | `Projectiles.ConfigId` names a projectile config that does not exist. Logged on the first shot, not at boot | use an existing config id, for example `Hyguns_Projectile_Config_Bullet` |
| `GunRegistry load failed: <error>` / `AmmoRegistry load failed: <error>` | a weapon or ammo file could not be scanned | read the error; usually a broken file in `Server/Item/Items/` |

## Expected Warnings

These appear on a healthy server and need no fix:

- `Unused key(s) in '<item>' file ...: WeaponCustomHUD, HyGuns`. Hytale does not know these blocks; HyGuns Plugin and WeaponCustomHUD read them
- `Could not resolve HyGuns asset pack version via AssetModule. Using 0.` and `HyGuns pack version 0 is outdated for some migrations. Required version: 3.5.0 or higher.` Only when the HyGuns content pack is not installed
