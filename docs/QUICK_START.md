# Quick Start

This page builds the smallest working HyGuns pack: one rifle, one ammo item and one WeaponCustomHUD preset.

The finished pack is in [`examples/MinimalPack`](../examples/MinimalPack). Copy it and rename things, or follow the steps below.

For every field of every block, use the [JSON Assets Guide](https://github.com/enso-x/HygunsDocs/wiki/JSON-Assets-guide).

## Requirements

For HyGuns `8.0.0`:

- Hytale Server `>=0.8.0 <0.9.0`
- Java `25`
- HyGuns Plugin `8.0.0`
- WeaponCustomHUD `>=1.3.0`

You do not need the HyGuns content pack to make your own weapons. HyGuns Plugin already ships the `Template_*` weapons, their sounds and the `Hyguns_Projectile_Config_Bullet` projectile config used below.

Full setup: [Install and Requirements](./INSTALL.md).

## 1. Pack Layout

```text
MinimalPack/
  manifest.json
  Server/
    Item/
      Items/
        Weapon_Minimal_Rifle.json
        Ammo_Minimal_Rifle.json
    WeaponCustomHUD/
      Presets/
        MinimalRifle.json
```

Notes:
- the item id is the file name without `.json`
- HyGuns reads weapon and ammo settings from every item file under `Server/Item/Items/`, including sub-folders
- the pack can be a folder or a `.zip` in the server `mods` folder

## 2. Manifest

```json
{
  "Group": "Example",
  "Name": "MinimalPack",
  "Version": "1.0.0",
  "ServerVersion": ">=0.8.0 <0.9.0",
  "Dependencies": {
    "thescar:HygunsPlugin": ">=8.0.0",
    "EnsoX:WeaponCustomHUD": ">=1.3.0"
  },
  "IncludesAssetPack": true
}
```

Notes:
- `ServerVersion` must match the running server, or the server logs a SEVERE warning for your pack
- the `EnsoX:WeaponCustomHUD` dependency is needed only because this pack ships a HUD preset
- if you reuse models, animations or sounds from the HyGuns content pack, also depend on `TheScar:HyGuns` `>=8.0.0`

## 3. Weapon

`Server/Item/Items/Weapon_Minimal_Rifle.json`, shortened. The full file is in the example pack.

```json
{
  "TranslationProperties": {
    "Name": "Minimal Rifle"
  },
  "Icon": "Icons/ItemsGenerated/Template_Rifle.png",
  "Model": "Items/Hypixel/Minigames/GunPvP/Weapons/Assault_Rifles/Assault_Rifle.blockymodel",
  "Texture": "Items/Hypixel/Minigames/GunPvP/Weapons/Assault_Rifles/Assault_Rifle_Texture.png",
  "MaxStack": 1,
  "PlayerAnimationsId": "Rifle",
  "MaxDurability": 600,
  "Interactions": {
    "Primary": {
      "Cooldown": {
        "Cooldown": 0.1
      },
      "RequireNewClick": false,
      "Interactions": [
        {
          "Type": "Hyguns_CanShoot",
          "Next": {
            "Type": "Hyguns_Shoot",
            "Failed": "Gun_Shoot_Fail"
          }
        }
      ]
    }
  },
  "WeaponCustomHUD": {
    "Enabled": true,
    "Preset": "MinimalRifle"
  },
  "HyGuns": {
    "WeaponSettings": {
      "Ammo": {
        "Family": "Bullet",
        "WeaponClass": ["Rifle"],
        "Capacity": 30,
        "Reload": {
          "Time": 1.2,
          "Amount": 30
        }
      },
      "Fire": {
        "Cooldown": 0.1
      },
      "Projectiles": {
        "ConfigId": "Hyguns_Projectile_Config_Bullet",
        "Count": 1,
        "Spread": 0.02,
        "Damage": 10
      }
    }
  }
}
```

The model, texture and icon are the same ones `Template_Rifle` uses. Replace them with your own when you have them.

Important:
- the block must be `HyGuns.WeaponSettings`. The old `HyGuns.Settings` key from `3.6.x` is not read any more, and a weapon that uses it loads as a normal item without gun settings
- the Hytale log prints `Unused key(s) ... WeaponCustomHUD, HyGuns` for every HyGuns item. This is expected: these blocks are read by the plugins, not by Hytale

## 4. Ammo

`Server/Item/Items/Ammo_Minimal_Rifle.json`:

```json
{
  "TranslationProperties": {
    "Name": "Minimal Rifle Ammo"
  },
  "Quality": "Common",
  "Model": "Items/Weapons/Arrow/Arrow.blockymodel",
  "Texture": "Items/Weapons/Arrow/Iron_Texture.png",
  "Icon": "Icons/ItemsGenerated/Weapon_Arrow_Iron.png",
  "MaxStack": 250,
  "Tags": {
    "Type": ["Ammo"]
  },
  "HyGuns": {
    "AmmoSettings": {
      "Family": "Bullet",
      "WeaponClass": "Rifle"
    }
  }
}
```

The arrow model is only a placeholder from vanilla Hytale.

Weapon and ammo matching works like this:

- weapon `Ammo.Family` must match ammo `AmmoSettings.Family`
- ammo `AmmoSettings.WeaponClass` must match one of the weapon `Ammo.WeaponClass` values

## 5. HUD Preset

`Server/WeaponCustomHUD/Presets/MinimalRifle.json`:

```json
{
  "OverrideRuneAbilities": true,
  "Abilities": {
    "Primary": {
      "Display": true,
      "Enabled": {
        "Default": true,
        "Reloading": false
      },
      "Icons": "WeaponCustomHUD/Icons/ShootAbility.png",
      "Cooldown": "FireDelay"
    },
    "Ability3": {
      "Display": true,
      "Enabled": {
        "Default": true,
        "Reloading": false
      },
      "Icons": "WeaponCustomHUD/Icons/ReloadAbility.png",
      "Cooldown": "Reloading"
    }
  }
}
```

The weapon points at it with `"Preset": "MinimalRifle"`. The preset root is already the WeaponCustomHUD settings object, so do not wrap it in another `WeaponCustomHUD` key.

You can also use the preset `HyGunsWeapon` that ships with HyGuns Plugin and skip this file. More: [WeaponCustomHUD](https://github.com/enso-x/HygunsDocs/wiki/WeaponCustomHUD).

## 6. Reload and Ammo Selection

Recommended reload input pattern, on `Ability3`:

```json
{
  "Type": "Charging",
  "DisplayProgress": false,
  "AllowIndefiniteHold": false,
  "Next": {
    "0": {
      "Type": "Hyguns_Reload"
    },
    "0.25": {
      "Type": "OpenCustomUI",
      "Page": {
        "Id": "AmmoSelection"
      }
    }
  }
}
```

A short press reloads. Holding opens the ammo selection wheel.

## 7. Important Fire Rule

Keep both of these on the weapon:

- `Interactions.Primary.Cooldown.Cooldown`
- `HyGuns.WeaponSettings.Fire.Cooldown`

Use the same base value on both.

## 8. Special Ammo

Ammo can change the weapon while it is loaded with `SettingsModifiers`:

```json
{
  "HyGuns": {
    "AmmoSettings": {
      "Family": "Bullet",
      "WeaponClass": "Rifle",
      "SettingsModifiers": {
        "Fire": {
          "Cooldown": "=0.3"
        },
        "Projectiles": {
          "Damage": "+5"
        }
      }
    }
  }
}
```

Numeric fields take `*`, `/`, `+`, `-` or `=` operations. The old `SettingsOverrides` key is not read any more.

More: [Weapon Settings Modifiers](https://github.com/enso-x/HygunsDocs/wiki/JSON-Assets-guide#weapon-settings-modifiers).

## 9. Weapon Animations

Gun parts (bolt, magazine, slide) follow the tracks of the `ThirdPerson` clip, in first person too.

Keep these rules for every animation entry that moves gun parts:

- the `ThirdPerson` clip carries the gun-part tracks
- the `ThirdPerson` clip is at least as long as the `FirstPerson` clip
- track names match the model part names exactly, including case

Details and examples:
- [Migration Guide v7.x -> v8.0.0](./migrations/MIGRATION_GUIDE_v8.0.0.md)

## 10. Test It

1. Put the pack in the server `mods` folder next to `HygunsPlugin-8.0.0.jar` and `WeaponCustomHUD-1.3.0.jar`.
2. Start the server and look for these lines:

```text
[AssetModule|P] Loaded pack: Example:MinimalPack from MinimalPack
[GunRegistry] GunRegistry loaded 6 item settings
```

`6` is the five `Template_*` weapons from HyGuns Plugin plus your rifle. With the HyGuns content pack installed the number is higher.

3. In game, run `/give Weapon_Minimal_Rifle` and `/give Ammo_Minimal_Rifle`, then reload and shoot.

If something does not load, see [Troubleshooting](./TROUBLESHOOTING.md).

## 11. Full Docs

- [Documentation index](../README.md)
- [JSON Assets Guide](https://github.com/enso-x/HygunsDocs/wiki/JSON-Assets-guide): every weapon, ammo, attachment and combat-state field
- [Interactions](https://github.com/enso-x/HygunsDocs/wiki/Interactions): every `Hyguns_*` interaction
- [Attachments Guide](https://github.com/enso-x/HygunsDocs/wiki/HyGuns-Attachments-Guide)
- [WeaponCustomHUD](https://github.com/enso-x/HygunsDocs/wiki/WeaponCustomHUD)
