# Migration Guide: v7.x -> v8.0.0

This release moves HyGuns to Hytale Update 8 (`0.8.x`). Weapon, ammo and attachment JSON settings did not change. What changes is the server version, Java, the required plugins, the rules for weapon animations and model part names, and the server API used by addons and plugins.

Sections 1-2 are for server owners, 3-7 for pack makers, 8 for addon and plugin developers.

Full list of changes:
- [HyGuns Plugin 8.0.0 Changelog](../changelogs/CHANGELOG_PLUGIN_v8.0.0.md)
- [Hyguns 8.0.0 Changelog](../changelogs/CHANGELOG_PACK_v8.0.0.md)
- [WeaponCustomHUD 1.3.0 Changelog](../changelogs/CHANGELOG_WEAPONCUSTOMHUD_v1.3.0.md)
- [EnsCore 1.3.0 Changelog](../changelogs/CHANGELOG_ENSCORE_v1.3.0.md)

## 1. Update the server and Java

Requirements for `8.0.0`:

- Hytale Server `>=0.8.0 <0.9.0`
- Java `25`

Notes:
- `8.0.0` does not run on `0.7.x`.
- For Update 7 servers keep HyGuns Plugin `7.0.0` and the HyGuns content pack `7.1.0`.

## 2. Update HyGuns and its dependencies

Install all of these together:

- HyGuns Plugin `8.0.0`
- HyGuns content pack `8.0.0`
- WeaponCustomHUD `1.3.0` or later

Notes:
- WeaponCustomHUD is a separate plugin and is required. HyGuns Plugin does not load without it.
- WeaponCustomHUD `1.2.0` does not load on Update 8.
- EnsCore `1.3.0` is embedded in HyGuns Plugin and WeaponCustomHUD. Do not install it separately.
- HyGuns Plugin and the HyGuns content pack should both be on `8.0.0`.

After the first start, check the server log for HyGuns asset or WorldGen errors.

## 3. Update your pack manifest

An `0.8` server warns about every mod whose `ServerVersion` still says `>=0.7.0 <0.8.0` and logs a SEVERE line for it. The mod still loads, but it was not made for this server.

Set the new range and the new plugin version in your pack `manifest.json`:

```json
{
  "ServerVersion": ">=0.8.0 <0.9.0",
  "Dependencies": {
    "thescar:HygunsPlugin": ">=8.0.0"
  }
}
```

Notes:
- this range matches every `0.8.x` release and excludes `0.7.x`;
- if your pack reuses models, clips or sounds from the HyGuns content pack, also depend on `TheScar:HyGuns` `>=8.0.0`.

## 4. Make third-person clips carry the gun parts

This is the rule the `8.0.0` weapons follow:

- a gun model's parts (bolt, magazine, slide) follow the tracks of the `ThirdPerson` clip, in first person too;
- the `FirstPerson` clip only moves the first-person arms;
- an animation entry ends when its `ThirdPerson` clip ends.

What this means for every animation entry that moves gun parts:

- the `ThirdPerson` clip must contain the gun-part tracks, with the same keyframes as in the `FirstPerson` clip;
- if the entry has a `ThirdPersonMoving` clip, it needs the same gun-part tracks;
- the `ThirdPerson` clip must be at least as long as the `FirstPerson` clip;
- `Speed` is shared by both views, so the parts stay in step with the first-person hands.

Example entry from `AK74M_Animations`:

```json
"Reload": {
  "FirstPerson": "Characters/Animations/Items/Dual_Handed/Assault_Rifle_Animations/AK_Series_Rifles_Animations/Reload_AK_FPS.blockyanim",
  "ThirdPerson": "Characters/Animations/Items/Dual_Handed/Assault_Rifle_Animations/AK_Series_Rifles_Animations/Reload_AK_ThirdPerson.blockyanim",
  "BlendingDuration": 0.1,
  "Speed": 1.5
}
```

Both clips are 180 frames long:

- `Reload_AK_FPS` has the arm tracks and the `BOLT`, `MAGAZINE`, `MAGAZINE_HAND` and `MAG_RELEASE` tracks
- `Reload_AK_ThirdPerson` has the same `BOLT`, `MAGAZINE`, `MAGAZINE_HAND` and `MAG_RELEASE` tracks

Typical symptoms:

- first-person arms play the reload but the bolt and magazine stay still: the `ThirdPerson` clip has no gun-part tracks;
- the reload is cut off before it finishes: the `ThirdPerson` clip is shorter than the `FirstPerson` clip;
- nothing plays at all: the entry has no `ThirdPerson` clip.

Important:
- do not point `ThirdPerson` at a first-person (`_FPS`) clip. The parts move, but the arm and the gun swing out to the side when seen by other players.
- copy only the gun-part tracks into the third-person clip, not the first-person arm tracks.

## 5. Match model part names exactly

Clips move parts by name, and the name is matched case-sensitively. A `slide` track does not move a part called `Slide`.

If your weapon plays shared HyGuns clips, its model parts need the names those clips use:

- shared pistol clips: `Slide`, `Magazine`
- Barret .50 Cal clips: `Barrel`, `MuzzleBrake`
- AK-74M reload (also used by the AK-47 and the M4A1-S): `BOLT`, `MAGAZINE`, `MAGAZINE_HAND`, `MAG_RELEASE`

Notes:
- rename the part in every model variant of the weapon (plain, scope, suppressor, scope + suppressor);
- a track without a matching part is ignored, the rest of the clip still plays;
- for the AK-74M reload the `MAGAZINE` pivot sits at the back top of the magazine, and `MAGAZINE_HAND` is a copy of the magazine used for the fresh one.

## 6. Check references to HyGuns animations

Animation set ids:

- a reload `Effects.ItemPlayerAnimationsId` must name an existing animation set, normally the same id as the weapon's `PlayerAnimationsId`;
- the pistol sets `Glock18`, `FiveSeven`, `USPS` and `DesertEagle` were renamed to `<Gun>_Animations` in `7.1.0`. A reload that still names the old id plays no animation.

```json
{
  "Type": "Hyguns_Reload",
  "Effects": {
    "ItemAnimationId": "Reload",
    "ItemPlayerAnimationsId": "AK74M_Animations"
  }
}
```

Paths to check:

- the old `Dual_Handed/AK47` and `Dual_Handed/AK74M` aim clips are removed, use the shared AK series clips;
- the AK-47 now uses `AK74M_Animations` as its `PlayerAnimationsId`;
- the Assault Rifle aim clips are in `Dual_Handed/Assault_Rifle_Animations/`, not `Dual_Handed/Assault_Rifle/`.

A clip path that does not exist logs a SEVERE error at server start, and the item that names it fails to load.

## 7. Move custom ore generation to WorldGen assets

Only for packs that add their own ores.

Update 8 no longer reads `Server/World/Default` or `Server/WorldGenOverlays`. Its cave generator loads cave types, cave nodes and block masks as assets, and each cave type adds itself to the zones' cave configurations.

For each ore and zone you need three files:

- `Server/WorldGen/CaveTypes/<Pack>/...`: the cave type, with `Entry`, `BlockMask` and `CaveConfigs`
- `Server/WorldGen/CaveNodes/<Pack>/...`: the vein shape and placement
- `Server/WorldGen/BlockMasks/<Pack>/...`: the rocks the ore may replace

Working examples are in the HyGuns content pack under `HyGuns/Ores` in each of these folders.

Notes:
- a cave node whose weights and children differ in length is rejected by the Update 8 cave loader;
- new ores appear in newly generated chunks only;
- worlds built with the newer `HytaleGenerator` (portal instances, for example) do not use cave types.

## 8. Addon and plugin developers

Plugins that use the APIs below have to be changed and rebuilt for Update 8. Java `25` is required.

### Scheduler

Update 8 removed `HytaleServer.SCHEDULED_EXECUTOR`. Use the task registry of your own plugin:

Before:

```java
HytaleServer.SCHEDULED_EXECUTOR.schedule(task, delayMs, TimeUnit.MILLISECONDS);
```

After:

```java
this.getTaskRegistry().schedule(task, delayMs, TimeUnit.MILLISECONDS);
```

Notes:
- `getTaskRegistry()` is a method of your `JavaPlugin`. The registry cancels pending tasks when the plugin shuts down.
- library code without a plugin instance can use `HytaleServer.get().getTaskRegistry()`, as EnsCore does.
- tasks run on virtual threads, not on one shared scheduler thread. If your code relied on that single thread to keep two tasks from overlapping, add your own lock.
- a task thread is still not a world thread. Hand world work to `world.execute(...)`.

### NPC data

Update 8 moved NPC data from `NPCEntity` to `NPCComponent`.

Before:

```java
NPCEntity npc = accessor.getComponent(ref, NPCEntity.getComponentType());
```

After:

```java
NPCComponent npc = accessor.getComponent(ref, NPCComponent.getComponentType());
```

Important:
- `NPCEntity` still exists, so old code compiles. NPCs no longer carry it, so every lookup returns `null` and every query matches nothing.
- the import changes from `com.hypixel.hytale.server.npc.entities.NPCEntity` to `com.hypixel.hytale.server.npc.components.NPCComponent`.
- `WeaponInteractionContext.npc()` in HyGuns Plugin now returns `NPCComponent`.

### Interaction packets

`UpdateInteractions` lost its max-id argument:

```java
new UpdateInteractions(UpdateType.AddOrUpdate, interactions);
```

### Manifest

```json
{
  "ServerVersion": ">=0.8.0 <0.9.0",
  "Dependencies": {
    "thescar:HygunsPlugin": ">=8.0.0"
  }
}
```

If your plugin uses the WeaponCustomHUD API directly, also depend on `EnsoX:WeaponCustomHUD` `>=1.3.0`.

### Build

HyGuns Plugin `8.0.0`, WeaponCustomHUD `1.3.0` and EnsCore `1.3.0` are built against the `0.8.0` release server. Build your addon against the same release.

## 9. Practical migration checklist

For every server:
- update to Hytale Server `0.8.x` and Java `25`
- install HyGuns Plugin `8.0.0`, the HyGuns content pack `8.0.0` and WeaponCustomHUD `1.3.0` or later
- remove WeaponCustomHUD `1.2.0`
- check the log for SEVERE errors after the first start

For every weapon pack:
- set `ServerVersion` to `>=0.8.0 <0.9.0`
- require `thescar:HygunsPlugin` `>=8.0.0`
- put the gun-part tracks into every `ThirdPerson` and `ThirdPersonMoving` clip that has a `FirstPerson` clip with moving parts
- make every `ThirdPerson` clip at least as long as its `FirstPerson` clip
- match part names to the clip tracks exactly, including case
- point every reload `ItemPlayerAnimationsId` at an existing animation set
- replace references to the removed AK aim clips
- move custom ores to `Server/WorldGen`

For every addon or plugin:
- rebuild with Java `25` against `0.8.x`
- replace `HytaleServer.SCHEDULED_EXECUTOR` with `getTaskRegistry()`
- replace `NPCEntity` lookups with `NPCComponent`
- use the two-argument `UpdateInteractions` constructor
- move world work inside scheduled tasks to `world.execute(...)`
