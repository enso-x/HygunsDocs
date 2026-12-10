# Quick Start

This page is the short version of the HyGuns content format.

If you want the full format reference, use:
- [Full Content Reference](./HYGUNS_CONTENT_REFERENCE.md)

## Requirements

For HyGuns `8.0.0`:

- Hytale Server `>=0.8.0 <0.9.0`
- Java `25`
- HyGuns Plugin `8.0.0`
- WeaponCustomHUD `>=1.3.0`

Your pack `manifest.json` should declare:

```json
{
  "ServerVersion": ">=0.8.0 <0.9.0",
  "Dependencies": {
    "thescar:HygunsPlugin": ">=8.0.0"
  }
}
```

## 1. Basic Weapon

Minimal working weapon:

```json
{
  "Interactions": {
    "Primary": {
      "Cooldown": {
        "Cooldown": 0.1
      },
      "RequireNewClick": false,
      "Interactions": [
        {
          "Type": "Hyguns_Shoot",
          "Failed": "Gun_Shoot_Fail"
        }
      ]
    }
  },
  "HyGuns": {
    "Settings": {
      "WeaponIcon": "Weapons/AK47.png",
      "Ammo": {
        "Family": "Bullet",
        "WeaponClass": ["Rifle"],
        "Capacity": 30,
        "Reload": {
          "Time": 2.4,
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
        "Damage": 17
      }
    }
  }
}
```

## 2. Basic Ammo

Minimal working ammo item:

```json
{
  "Quality": "Common",
  "HyGuns": {
    "AmmoSettings": {
      "Family": "Bullet",
      "WeaponClass": "Rifle",
      "Icon": "Ammo/Ammo_Rifle.png"
    }
  }
}
```

## 3. Compatibility

Weapon and ammo matching works like this:

- weapon `Ammo.Family` must match ammo `AmmoSettings.Family`
- ammo `AmmoSettings.WeaponClass` must match one of the weapon `Ammo.WeaponClass` values

## 4. Special Ammo

Ammo can override weapon settings:

```json
"SettingsOverrides": {
  "Fire": {
    "Cooldown": 5.0
  },
  "Projectiles": {
    "Damage": 24
  }
}
```

This is useful for:

- teleport ammo
- explosive ammo
- armor-piercing ammo
- utility ammo with long cooldowns

## 5. Important Fire Rule

Keep both of these on the weapon:

- `Interactions.Primary.Cooldown.Cooldown`
- `HyGuns.Settings.Fire.Cooldown`

Use the same base value on both.

## 6. Reload and Ammo Selection

Recommended reload input pattern:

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

## 7. Weapon Animations

Gun parts (bolt, magazine, slide) follow the tracks of the `ThirdPerson` clip, in first person too.

Keep these rules for every animation entry that moves gun parts:

- the `ThirdPerson` clip carries the gun-part tracks
- the `ThirdPerson` clip is at least as long as the `FirstPerson` clip
- track names match the model part names exactly, including case

Details and examples:
- [Migration Guide v7.x -> v8.0.0](./migrations/MIGRATION_GUIDE_v8.0.0.md)

## 8. Full Docs

For the complete list of fields, defaults, aliases, and ammo interaction handlers:
- [Full Content Reference](./HYGUNS_CONTENT_REFERENCE.md)
- [Migration Guide](./MIGRATION_GUIDE_v3.6.0.md)
- [Migration Guide v7.x -> v8.0.0](./migrations/MIGRATION_GUIDE_v8.0.0.md)
