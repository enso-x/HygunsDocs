# MinimalPack

The smallest working HyGuns pack: one rifle, one ammo item and one WeaponCustomHUD preset. It is the pack built in the [Quick Start](../../docs/QUICK_START.md).

Tested on Hytale Server `0.8.0` with HyGuns Plugin `8.0.0` and WeaponCustomHUD `1.3.0`, without the HyGuns content pack.

## Files

| File | What it does |
|---|---|
| `manifest.json` | pack id `Example:MinimalPack`, server range and dependencies |
| `Server/Item/Items/Weapon_Minimal_Rifle.json` | the rifle: `Template_Rifle` model and sounds, `HyGuns.WeaponSettings`, shoot and reload interactions |
| `Server/Item/Items/Ammo_Minimal_Rifle.json` | the ammo: `Bullet` family, `Rifle` class |
| `Server/WeaponCustomHUD/Presets/MinimalRifle.json` | HUD preset with the shoot and reload slots |

The rifle uses only assets from vanilla Hytale and from HyGuns Plugin, so the pack has no `Common/` folder. When you add your own models, textures, icons or sounds, put them under `Common/` and point the item at them.

## Use It

1. Copy the `MinimalPack` folder into the server `mods` folder, next to `HygunsPlugin-8.0.0.jar` and `WeaponCustomHUD-1.3.0.jar`.
2. Start the server. The log should show:

```text
[AssetModule|P] Loaded pack: Example:MinimalPack from MinimalPack
[GunRegistry] GunRegistry loaded 6 item settings
```

3. In game, run `/give Weapon_Minimal_Rifle` and `/give Ammo_Minimal_Rifle`.

## Make It Yours

- change `Group` and `Name` in `manifest.json`
- rename the item files; the file name is the item id
- keep the weapon `Ammo.Family` and `Ammo.WeaponClass` matching the ammo `Family` and `WeaponClass`
- keep `Interactions.Primary.Cooldown.Cooldown` and `HyGuns.WeaponSettings.Fire.Cooldown` equal
