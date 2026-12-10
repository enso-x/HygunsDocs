# HyGuns Documentation

Public documentation repository for the HyGuns mod and HyGuns Plugin.

Current documented release: `v8.0.0` (HyGuns Plugin and HyGuns content pack, with WeaponCustomHUD `1.3.0` and EnsCore `1.3.0`).

## Start

- [Install and Requirements](./docs/INSTALL.md): which jars, versions and the pack manifest
- [Quick Start](./docs/QUICK_START.md): build a pack with one weapon, one ammo and one HUD preset
- [Minimal example pack](./examples/MinimalPack): the Quick Start pack, ready to copy
- [Troubleshooting Boot Errors](./docs/TROUBLESHOOTING.md): log line, cause and fix

## Reference

- [JSON Assets Guide](https://github.com/enso-x/HygunsDocs/wiki/JSON-Assets-guide): every field of `HyGuns.WeaponSettings`, `HyGuns.AmmoSettings`, `HyGuns.AttachmentSettings`, combat states, NPC settings and the WeaponCustomHUD block
- [Interactions](https://github.com/enso-x/HygunsDocs/wiki/Interactions): every `Hyguns_*` interaction with fields and examples
- [Attachments Compatibility Table](https://github.com/enso-x/HygunsDocs/wiki/Attachments-compatibility-table)

## Guides

- [HyGuns Attachments Guide](https://github.com/enso-x/HygunsDocs/wiki/HyGuns-Attachments-Guide): attachment types, slots, attachment items and a full rifle example
- [WeaponCustomHUD](https://github.com/enso-x/HygunsDocs/wiki/WeaponCustomHUD): HUD setup, presets, states, cooldowns, `WCHud_*` interactions and HUD troubleshooting

## Migration Guides

- [Migration Guide v7.x -> v8.0.0](./docs/migrations/MIGRATION_GUIDE_v8.0.0.md)
- [Migration Guide v3.5.2 -> v3.6.0](./docs/migrations/MIGRATION_GUIDE_v3.6.0.md)

## Changelogs

`8.0.0`:
- [HyGuns Plugin Changelog v8.0.0](./docs/changelogs/CHANGELOG_PLUGIN_v8.0.0.md)
- [HyGuns Pack Changelog v8.0.0](./docs/changelogs/CHANGELOG_PACK_v8.0.0.md)
- [WeaponCustomHUD Changelog v1.3.0](./docs/changelogs/CHANGELOG_WEAPONCUSTOMHUD_v1.3.0.md)
- [EnsCore Changelog v1.3.0](./docs/changelogs/CHANGELOG_ENSCORE_v1.3.0.md)

Older:
- [Plugin Changelog v6.0.0](https://github.com/enso-x/HygunsDocs/wiki/%5BPlugin%5D-Changelog-v6.0.0)
- [Pack Changelog v6.0.0](https://github.com/enso-x/HygunsDocs/wiki/%5BPack%5D-Changelog-v6.0.0)
- [Changelog v5.1.0](https://github.com/enso-x/HygunsDocs/wiki/Changelog-v5.1.0)
- [Changelog v4.1.3](https://github.com/enso-x/HygunsDocs/wiki/Changelog-v4.1.3)
- [Changelog v4.1.1](https://github.com/enso-x/HygunsDocs/wiki/Hyguns-Changelog-v4.1.1)
- [Changelog v4.1.0](https://github.com/enso-x/HygunsDocs/wiki/Changelog-v4.1.0)
- [Changelog v3.6.1](https://github.com/enso-x/HygunsDocs/wiki/Changelog-v3.6.1)
- [Changelog v3.6.0](./docs/changelogs/CHANGELOG_v3.6.0.md)

## Legacy `3.6.x` Format

These pages describe the old `HyGuns.Settings` format. HyGuns Plugin `5.x` and later do not read it.

- [Content Reference (3.6.x)](./docs/HYGUNS_CONTENT_REFERENCE.md)

## What HyGuns Supports

- custom weapons, ammo items and ammo selection UI
- ammo-based weapon modifiers
- weapon attachments with slots, durability and an attachment UI
- combat states such as aiming, with their own weapon modifiers
- custom projectile behavior, wall penetration and auto-guided ammo
- ammo impact interactions
- weapon heat
- NPC gunners
- the weapon ability HUD through WeaponCustomHUD
- repair flow and repair kit content

## Fire Cooldown Warning

For normal weapon fire-rate behavior, weapons should define both:

- `Interactions.Primary.Cooldown.Cooldown`
- `HyGuns.WeaponSettings.Fire.Cooldown`

Recommended rule:
- keep both values equal for the base weapon
- use ammo modifiers only when special ammo should add extra server-side delay

## Weapon Animation Warning

Gun parts (bolt, magazine, slide) follow the tracks of the third-person clip, in first person too.

Recommended rule:
- put the gun-part tracks into the third-person clip
- keep the third-person clip at least as long as the first-person clip
- match part names exactly, they are case-sensitive

## Repository Layout

- `docs/`: install, quick start and troubleshooting pages
- `docs/migrations/`: migration guides
- `docs/changelogs/`: changelogs kept in this repository
- `examples/`: example packs
- `CURSEFORGE_DESCRIPTION.md`, `MOD_PAGE_SHORT.md`: store page texts
