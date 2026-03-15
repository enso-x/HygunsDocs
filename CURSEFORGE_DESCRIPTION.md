# HyGuns Plugin

HyGuns Plugin is a content-focused gun systems library for Hytale.  
It lets you build advanced firearms, ammo types, reload flows, and projectile behaviors through JSON configuration instead of custom code.

## What This Mod Does

HyGuns Plugin adds the core systems needed to build your own weapon content pack:

- item-based ammo tracking
- reload logic
- ammo HUD and ammo icons
- ammo selection UI
- custom shooting interaction
- custom reload interaction
- per-weapon settings in JSON
- per-ammo overrides in JSON
- ammo-based hit behavior
- wall penetration
- guided ammo support
- repair flow support

## Built for Content Creators

This mod is designed for creators who want to add complex gun mechanics without writing Java code.

You define your weapons and ammo in item JSON files:

- weapons use `HyGuns.Settings`
- ammo items use `HyGuns.AmmoSettings`

That means you can build:

- rifles
- pistols
- shotguns
- snipers
- SMGs
- flamethrowers
- special utility ammo
- teleport ammo
- armor-piercing ammo
- status-effect ammo

## Main Features

### Weapon Settings

Weapons support configurable:

- ammo family and weapon class matching
- magazine capacity
- reload time
- reload amount
- fire cooldown
- projectile config id
- projectile entity id
- spread
- projectile count
- damage
- damage multipliers
- wall penetration
- ammo guidance

### Ammo System

Ammo items are first-class content entries.

Each ammo type can define:

- compatibility rules
- HUD icon
- default selection quality
- weapon stat overrides
- on-hit interactions

This allows one weapon to support multiple ammo types with different behavior.

### Ammo Overrides

Ammo can override weapon settings such as:

- damage
- spread
- wall penetration
- fire cooldown
- projectile behavior

Example use cases:

- heavy ammo that fires more slowly but hits harder
- teleport ammo with a long server-side cooldown
- utility ammo with custom hit effects

### Ammo Hit Interactions

Supported custom ammo impact handlers currently include:

- `ApplyEffect`
- `ClearEntityEffect`
- `TeleportToBlockHit`

## Included Systems

HyGuns Plugin currently includes:

- `Hyguns_Shoot`
- `Hyguns_Reload`
- ammo selection page
- repair page
- repair kit content
- template weapon examples

## Important Fire Cooldown Note

For normal weapon fire-rate behavior, configure both:

- `Interactions.Primary.Cooldown.Cooldown`
- `HyGuns.Settings.Fire.Cooldown`

Recommended rule:

- keep both values equal for the base weapon
- use ammo overrides only when special ammo should add extra server-side delay

## Documentation

Full documentation and setup guides:

**GitHub Wiki:**  
https://github.com/enso-x/HygunsDocs/wiki/

Useful pages:

- Quick Start
- Full Content Reference
- Migration Guide
- Changelog

## Who Is This For

HyGuns Plugin is for:

- weapon mod authors
- content pack creators
- JSON-driven modders
- teams building firearm systems on top of a reusable library

If you want to build advanced guns and ammo without maintaining your own full weapon framework, this plugin is made for that workflow.
