# HyGuns Documentation

Public documentation repository for the HyGuns mod.

## Start Here

If you are a player, modpack author, or content creator, start with these pages:

- [Quick Start](./docs/QUICK_START.md)
- [Content Reference](./docs/HYGUNS_CONTENT_REFERENCE.md)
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

## Fire Cooldown Warning

For normal weapon fire-rate behavior, weapons should define both:

- `Interactions.Primary.Cooldown.Cooldown`
- `HyGuns.Settings.Fire.Cooldown`

Recommended rule:
- keep both values equal for the base weapon
- use ammo overrides only when special ammo should add extra server-side delay

## Repository Layout

- [`docs/QUICK_START.md`](./docs/QUICK_START.md): short setup and usage guide
- [`docs/HYGUNS_CONTENT_REFERENCE.md`](./docs/HYGUNS_CONTENT_REFERENCE.md): full reference for all supported weapon and ammo settings
- [`docs/migrations/MIGRATION_GUIDE_v3.6.0.md`](./docs/migrations/MIGRATION_GUIDE_v3.6.0.md): migration from older format to `3.6.0`
- [`docs/changelogs/CHANGELOG_v3.6.0.md`](./docs/changelogs/CHANGELOG_v3.6.0.md): release summary

## Version

Current documented release:
- `v3.6.0`
