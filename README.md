# HyGuns Documentation

Public documentation repository for the HyGuns mod.

## Start Here

If you are a player, modpack author, or content creator, start with these pages:

- [Quick Start](./docs/QUICK_START.md)
- [Content Reference](./docs/HYGUNS_CONTENT_REFERENCE.md)
- [Migration Guide v7.x -> v8.0.0](./docs/migrations/MIGRATION_GUIDE_v8.0.0.md)
- [HyGuns Plugin Changelog v8.0.0](./docs/changelogs/CHANGELOG_PLUGIN_v8.0.0.md)
- [HyGuns Pack Changelog v8.0.0](./docs/changelogs/CHANGELOG_PACK_v8.0.0.md)
- [WeaponCustomHUD Changelog v1.3.0](./docs/changelogs/CHANGELOG_WEAPONCUSTOMHUD_v1.3.0.md)
- [EnsCore Changelog v1.3.0](./docs/changelogs/CHANGELOG_ENSCORE_v1.3.0.md)

Older releases:

- [Migration Guide v3.5.2 -> v3.6.0](./docs/migrations/MIGRATION_GUIDE_v3.6.0.md)
- [Changelog v3.6.0](./docs/changelogs/CHANGELOG_v3.6.0.md)

## What HyGuns Supports

- custom weapons
- custom ammo items
- ammo selection UI
- ammo-based weapon overrides
- custom projectile behavior
- ammo impact interactions
- wall penetration
- auto-guided ammo
- repair flow and repair kit content

## Requirements

HyGuns `8.0.0` needs:

- Hytale Server `>=0.8.0 <0.9.0`
- Java `25`
- HyGuns Plugin `8.0.0` and the HyGuns content pack `8.0.0`
- WeaponCustomHUD `>=1.3.0` (separate plugin)

EnsCore `1.3.0` is embedded and does not need to be installed separately.

Your own pack or addon needs this in its manifest:

- `ServerVersion`: `>=0.8.0 <0.9.0`
- dependency `thescar:HygunsPlugin`: `>=8.0.0`

## Fire Cooldown Warning

For normal weapon fire-rate behavior, weapons should define both:

- `Interactions.Primary.Cooldown.Cooldown`
- `HyGuns.Settings.Fire.Cooldown`

Recommended rule:
- keep both values equal for the base weapon
- use ammo overrides only when special ammo should add extra server-side delay

## Weapon Animation Warning

Gun parts (bolt, magazine, slide) follow the tracks of the third-person clip, in first person too.

Recommended rule:
- put the gun-part tracks into the third-person clip
- keep the third-person clip at least as long as the first-person clip
- match part names exactly, they are case-sensitive

## Repository Layout

- [`docs/QUICK_START.md`](./docs/QUICK_START.md): short setup and usage guide
- [`docs/HYGUNS_CONTENT_REFERENCE.md`](./docs/HYGUNS_CONTENT_REFERENCE.md): full reference for all supported weapon and ammo settings
- [`docs/migrations/MIGRATION_GUIDE_v3.6.0.md`](./docs/migrations/MIGRATION_GUIDE_v3.6.0.md): migration from older format to `3.6.0`
- [`docs/changelogs/CHANGELOG_v3.6.0.md`](./docs/changelogs/CHANGELOG_v3.6.0.md): release summary
- [`docs/migrations/MIGRATION_GUIDE_v8.0.0.md`](./docs/migrations/MIGRATION_GUIDE_v8.0.0.md): migration from `7.x` to `8.0.0` for servers, packs and addons
- [`docs/changelogs/CHANGELOG_PLUGIN_v8.0.0.md`](./docs/changelogs/CHANGELOG_PLUGIN_v8.0.0.md): HyGuns Plugin `8.0.0`
- [`docs/changelogs/CHANGELOG_PACK_v8.0.0.md`](./docs/changelogs/CHANGELOG_PACK_v8.0.0.md): HyGuns content pack `8.0.0`
- [`docs/changelogs/CHANGELOG_WEAPONCUSTOMHUD_v1.3.0.md`](./docs/changelogs/CHANGELOG_WEAPONCUSTOMHUD_v1.3.0.md): WeaponCustomHUD `1.3.0`
- [`docs/changelogs/CHANGELOG_ENSCORE_v1.3.0.md`](./docs/changelogs/CHANGELOG_ENSCORE_v1.3.0.md): EnsCore `1.3.0`

## Version

Current documented release:
- `v8.0.0` (HyGuns Plugin and HyGuns content pack, with WeaponCustomHUD `1.3.0` and EnsCore `1.3.0`)

Notes:
- Quick Start and Content Reference still describe the `v3.6.0` JSON format.
- Current weapons use `HyGuns.WeaponSettings`. The current JSON blocks, interactions, attachments and WeaponCustomHUD guides are in the [wiki](https://github.com/enso-x/HygunsDocs/wiki).
