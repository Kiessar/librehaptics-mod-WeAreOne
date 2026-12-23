# We Are One EventTap (clean-room LibreHaptics haptics)

Clean-room **0.1.0-beta** haptics mod for **We Are One** (Steam appid 1669500, Unity IL2CPP).
Generated with EventForge from the game's own decompiled code (`dump.cs` -> extracted events -> hook
selection -> generated BepInEx plugin); 7 hooks, 7 LHFX rules,
7 effect tags, original first-pass mapping (no vendor code or assets).

Speaks the **LibreHaptics LH Native ABI** (64-byte `LH_EventPacket` over UDP 127.0.0.1:19800
+ Windows SHM ring; `SendSetActiveGame("pc-WeAreOne")`); the release asset is the `LhNative` variant.
The LibreHaptics Player forwards the packets to the vest/haptics device.

## Install

- **LibreHaptics Player (MODS tab, catalogue):** install the release asset; it drops `WeAreOneEventTap.dll` into
  `BepInEx/plugins`.
- **Manual:** copy `WeAreOneEventTap.dll ` from the release zip into `<game>/BepInEx/plugins/`.
- **Requires** BepInEx 6.0.0-be.788 (IL2CPP, with `BepInEx/interop`) installed in the game folder (the zip carries only the plugin DLL).

Config: `BepInEx/config/dev.chris.eventforge.weareone.cfg` (transport host/port/ActiveGame, capture). Runtime mapping override:
`<game>/BepInEx/config/EventForge/WeAreOneEventTap/mapping.json` (hot reload, no rebuild;
the same JSON is embedded in the DLL as `src/DefaultMapping.g.cs`).

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks (game events) | bus | intensity | fill/position | decay ms |
|---|---|---|---|---|---|
| `WeAreOneGunfire` | `FlatHeads.PistolBase.ShootHaptics` | WEAPON_RECOIL | `0.35` | `front` | 170 |
| `WeAreOneReload` | `FlatHeads.PistolBase.ReloadHaptics` | WEAPON_RECOIL | `0.40` | `front` | 200 |
| `WeAreOneDeath` | `FlatHeads.PlayerClone.Die` | PLAYER_VITALS | `0.60` | `both` | 700 |
| `WeAreOneEnemyKilled` | `FlatHeads.Enemy.Die` | CRITICAL_IMPACT | `0.55` | `front` | 200 |
| `WeAreOneBulletReflect` | `FlatHeads.Bullet.ReflectBullet` | CRITICAL_IMPACT | `0.45` | `front` | 140 |
| `WeAreOneSapBurst` | `FlatHeads.SapBullet.Explode` | ENVIRONMENT | `0.65` | `both` | 350 |
| `WeAreOneFallAlert` | `FPSWalkerEnhanced.FallingDamageAlert` | CRITICAL_IMPACT | `0.55` | `both` | 250 |

## Mapping

`mapping.json` is the source of truth; table in `docs/MAPPING.md`, tuning state and open items in
`docs/TUNING.md`. Check offline:

    python -m lhmodengine validate mapping.json
    python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run

## Build

    export EVENTFORGE_GAME_DIR="<game install dir>"
    ./scripts/build_release.sh 0.1.0-beta        # builds src/ (LhNative) -> dist/WeAreOneEventTap-0.1.0-beta.zip

`src/` is the generated plugin project (Plugin.cs, Defs.g.cs, Patches.g.cs, Runtime/); the mapping is
embedded with `python -m eventforge gen ... --default-mapping mapping.json`.

## Status

`0.1.0-beta`: built and installed offline, **playtest pending** (first in-game run = capture + tune).
`dev/` holds the extracted event list (`events.json`) and the extraction report.
