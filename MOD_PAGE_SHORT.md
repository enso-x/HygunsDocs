# HyGuns

HyGuns is a configurable firearm framework for Hytale content packs.

It gives you a full gun and ammo pipeline instead of a single hardcoded weapon set. You can build pistols, rifles, shotguns, sniper rifles, flamethrowers, special ammo variants, custom projectile behavior, and ammo-driven weapon logic inside your own pack.

## Features

- Custom guns with configurable magazine, reload, recoil, spread, damage, burst, and fire cooldown settings
- Custom ammo items with their own icons, ammo families, weapon class restrictions, and stack behavior
- Ammo selection UI for weapons that support multiple ammo variants
- Ammo-based weapon overrides for damage, spread, projectile count, penetration, fire cooldown, and more
- Custom projectile configs, including guided projectiles and wall penetration
- Ammo hit interactions for special effects such as teleport, status effects, and other scripted impact behavior
- Repair flow for weapons, including repair kit content

## For Content Creators

HyGuns is built for pack authors who want to create their own weapons instead of editing source code.

- Weapon settings live under `HyGuns.Settings`
- Ammo settings live under `HyGuns.AmmoSettings`
- Special ammo can change how the same weapon behaves without duplicating the weapon item

## Documentation

Full documentation, setup guides, migration notes, and setting reference:

- [HyGuns Wiki](https://github.com/enso-x/HygunsDocs/wiki/)

The wiki includes:

- Quick start setup
- Full weapon setting reference
- Full ammo setting reference
- Migration guide for `3.5.2 -> 3.6.0`
- Changelog for `3.6.0`

## Version Notes

Current documented format is based on `v3.6.0`.

If you are updating older content, check the migration guide in the wiki before moving weapons or ammo configs to the new format.
