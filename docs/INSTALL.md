# Install and Requirements

This page is for server owners and for pack makers who need a test server.

## What to Install

| File | What it is | Needed for |
|---|---|---|
| `HygunsPlugin-8.0.0.jar` | HyGuns Plugin: guns, ammo, attachments, HUD integration. Also ships the `Template_*` weapons | everything |
| `WeaponCustomHUD-1.3.0.jar` | Separate plugin that draws the weapon ability HUD | everything, HyGuns Plugin does not load without it |
| `Hyguns-8.0.0.zip` | HyGuns content pack: the HyGuns weapons, ammo, attachments, models and sounds | servers that want the HyGuns weapons, and packs that reuse its assets |

EnsCore `1.3.0` is embedded in HyGuns Plugin and WeaponCustomHUD. Do not install it separately.

Put all of them in the server `mods` folder.

## Versions

| HyGuns Plugin | HyGuns content pack | Hytale Server | WeaponCustomHUD | EnsCore (embedded) | Java |
|---|---|---|---|---|---|
| `8.0.0` | `8.0.0` | `>=0.8.0 <0.9.0` (Update 8) | `>=1.3.0` | `1.3.0` | `25` |
| `7.0.0` | `7.1.0` | `>=0.7.0 <0.8.0` (Update 7) | `>=1.2.0` | `1.2.0` | `25` |
| `6.0.0` | `6.0.0` | `>=0.6.0 <0.7.0` | `1.1.0` | `1.1.0` | `25` |

Notes:
- HyGuns Plugin and the HyGuns content pack should always be on the same major version
- WeaponCustomHUD `1.2.0` does not load on Update 8
- `8.0.0` does not run on `0.7.x`. For Update 7 servers keep the `7.x` row

## Your Pack Manifest

A pack that uses HyGuns needs this in its `manifest.json`:

```json
{
  "ServerVersion": ">=0.8.0 <0.9.0",
  "Dependencies": {
    "thescar:HygunsPlugin": ">=8.0.0"
  },
  "IncludesAssetPack": true
}
```

Add dependencies only for what the pack uses:

| Your pack uses | Add dependency |
|---|---|
| HyGuns weapon, ammo or attachment settings | `thescar:HygunsPlugin` `>=8.0.0` |
| its own WeaponCustomHUD presets under `Server/WeaponCustomHUD/Presets` | `EnsoX:WeaponCustomHUD` `>=1.3.0` |
| models, animations, sounds or items from the HyGuns content pack | `TheScar:HyGuns` `>=8.0.0` |

Notes:
- a pack can be a folder or a `.zip` in the `mods` folder
- a pack whose `ServerVersion` does not match the server still loads, but the server logs a SEVERE warning for it. Keep the range current
- a missing required dependency stops the server during boot. See [Troubleshooting](./TROUBLESHOOTING.md)

## Check the First Boot

A working `8.0.0` install prints these lines:

```text
[PluginManager] - thescar:HygunsPlugin from path HygunsPlugin-8.0.0.jar
[PluginManager] - EnsoX:WeaponCustomHUD from path WeaponCustomHUD-1.3.0.jar
[WCHud] Hello from EnsoX:WeaponCustomHUD version 1.3.0
[HygunsPluginMain] Hello from thescar:HygunsPlugin version 8.0.0
[GunRegistry] GunRegistry loaded 26 item settings
[HytaleServer] Universe ready!
```

`26` is HyGuns Plugin with the HyGuns content pack `8.0.0`. Your own packs add to it.

These warnings are expected and can be ignored:

- `Unused key(s) in '<item>' file ...: WeaponCustomHUD, HyGuns`. Hytale does not know these blocks; the plugins read them
- `Could not resolve HyGuns asset pack version via AssetModule. Using 0.` and `HyGuns pack version 0 is outdated for some migrations`. Printed when the HyGuns content pack is not installed. The plugin then skips its migration of pre-`3.5.0` HyGuns item ids, which are content pack items

If you see other HyGuns errors, see [Troubleshooting](./TROUBLESHOOTING.md).

## Updating From 7.x

Follow the [Migration Guide v7.x -> v8.0.0](./migrations/MIGRATION_GUIDE_v8.0.0.md).
