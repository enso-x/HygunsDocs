# HyGuns

HyGuns is a configurable firearm mod framework for Hytale content packs.

It supports:

- custom guns
- custom ammo types
- ammo-based weapon overrides
- ammo selection UI
- projectile customization
- on-hit ammo effects
- wall penetration
- auto-guided ammo
- repair flow and repair kit content

## Main Features

- Weapons use a clean nested settings format under `HyGuns.Settings`
- Ammo is configured directly on ammo items through `HyGuns.AmmoSettings`
- Special ammo can override damage, spread, wall penetration, fire cooldown, and more
- Ammo items can execute impact interactions like status effects or teleport behavior

## Important Format Note

For normal weapon fire-rate behavior, configure both:

- `Interactions.Primary.Cooldown.Cooldown`
- `HyGuns.Settings.Fire.Cooldown`

Recommended rule:
- keep both values equal on the base weapon
- use ammo overrides only when special ammo should add extra server-side delay

## Documentation

Full documentation:
- `README.md`
- `docs/QUICK_START.md`
- `docs/HYGUNS_CONTENT_REFERENCE.md`
- `docs/MIGRATION_GUIDE_v3.6.0.md`
- `docs/CHANGELOG_v3.6.0.md`

Suggested public docs link:
- `https://github.com/<your-name>/<your-docs-repo>`

## Minimal Weapon Example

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
          "Type": "Hyguns_Shoot"
        }
      ]
    }
  },
  "HyGuns": {
    "Settings": {
      "Ammo": {
        "Family": "Bullet",
        "WeaponClass": ["Rifle"],
        "Capacity": 30,
        "Reload": {
          "Time": 2.0,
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

## Minimal Ammo Example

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
