# We Are One EventTap — mapping (0.1.0-beta)

`mapping.json` (LHFX v1.1, 7 rules -> 7 effect tags) for **We Are One** (`pc-WeAreOne`, Steam appid 1669500).

First-pass original design: each rule fires one LHFX effect on one hook (`on`, plus optional `when` condition and `cooldown_ms`/`mutex`). Edit in the LH Mapper / LH Editor; verify offline with `python -m lhmodengine validate mapping.json` and `python -m lhmodengine dispatch mapping.json <Event> k=v --dry-run`.

## Rules

| # | event (`on`) | when | effect tag | effect name | bus | intensity | zone/fill | decay ms | cooldown ms | mutex |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `FlatHeads.PistolBase.ShootHaptics` | — | `WeAreOneGunfire` | Pistol fire | WEAPON_RECOIL | `0.35` | Torso/`front` | 170 | 70 | — |
| 2 | `FlatHeads.PistolBase.ReloadHaptics` | — | `WeAreOneReload` | Pistol reload | WEAPON_RECOIL | `0.40` | Torso/`front` | 200 | 200 | — |
| 3 | `FlatHeads.PlayerClone.Die` | — | `WeAreOneDeath` | Player clone death | PLAYER_VITALS | `0.60` | Torso/`both` | 700 | 1000 | — |
| 4 | `FlatHeads.Enemy.Die` | — | `WeAreOneEnemyKilled` | Enemy killed | CRITICAL_IMPACT | `0.55` | Torso/`front` | 200 | 120 | — |
| 5 | `FlatHeads.Bullet.ReflectBullet` | — | `WeAreOneBulletReflect` | Bullet reflected | CRITICAL_IMPACT | `0.45` | Torso/`front` | 140 | 100 | — |
| 6 | `FlatHeads.SapBullet.Explode` | — | `WeAreOneSapBurst` | Sap bullet burst | ENVIRONMENT | `0.65` | Torso/`both` | 350 | 300 | — |
| 7 | `FPSWalkerEnhanced.FallingDamageAlert` | — | `WeAreOneFallAlert` | Fall damage alert | CRITICAL_IMPACT | `0.55` | Torso/`both` | 250 | 500 | — |

## Effect tags (LHFX `metadata.id`, `.lhfxpack` override keys)

| effect tag | hooks | bus | tags |
|---|---|---|---|
| `WeAreOneGunfire` | `FlatHeads.PistolBase.ShootHaptics` | WEAPON_RECOIL | combat, gunfire |
| `WeAreOneReload` | `FlatHeads.PistolBase.ReloadHaptics` | WEAPON_RECOIL | combat, reload |
| `WeAreOneDeath` | `FlatHeads.PlayerClone.Die` | PLAYER_VITALS | death |
| `WeAreOneEnemyKilled` | `FlatHeads.Enemy.Die` | CRITICAL_IMPACT | combat, kill |
| `WeAreOneBulletReflect` | `FlatHeads.Bullet.ReflectBullet` | CRITICAL_IMPACT | combat |
| `WeAreOneSapBurst` | `FlatHeads.SapBullet.Explode` | ENVIRONMENT | impact, explosion |
| `WeAreOneFallAlert` | `FPSWalkerEnhanced.FallingDamageAlert` | CRITICAL_IMPACT | damage |
