# We Are One EventTap — tuning state (0.1.0-beta)

## Status

- **Built and installed offline, not yet playtested.** No in-game capture exists yet, so every
  intensity/decay/cooldown number in `mapping.json` is a first-pass design value (own design, clean-room).
- First playtest run: start the LibreHaptics Player (LH Native, UDP 19800) and the game, play 2-3 min,
  then read `<game>/BepInEx/eventforge/*events.jsonl` / `BepInEx/LogOutput.log` to see which hooks fired.

## Target

- **We Are One** Steam appid 1669500, `We Are One.exe`, folder `Help Yourself`, Unity IL2CPP,
  BepInEx 6.0.0-be.788, `WeAreOneEventTap.dll`.
- Plugin guid `dev.chris.eventforge.weareone`, active game `pc-WeAreOne`, variant `LhNative`.
- 7 hooks / 7 rules / 7 effect tags.

## Hooks (from `src/generation.json`)

| event id | category | score |
|---|---|---|
| `FlatHeads.PlayerClone.Die` | death | 0.8 |
| `FlatHeads.SapBullet.Explode` | impact | 0.8 |
| `FPSWalkerEnhanced.FallingDamageAlert` | damage | 0.74 |
| `FlatHeads.Bullet.ReflectBullet` | combat | 0.72 |
| `FlatHeads.Enemy.Die` | death | 0.69 |
| `FlatHeads.PistolBase.ReloadHaptics` | combat | 0.59 |
| `FlatHeads.PistolBase.ShootHaptics` | combat | 0.59 |

## Rebuild / re-tune

- Mapping only (no rebuild): edit `mapping.json` and copy it to
  `<game>/BepInEx/config/EventForge/WeAreOneEventTap/mapping.json` (hot reload).
- Ship a changed default mapping: embed it (`eventforge gen ... --default-mapping mapping.json` or update
  `src/DefaultMapping.g.cs` + `src/mapping.default.json`), then
  `EVENTFORGE_GAME_DIR=<game dir> ./scripts/build_release.sh <version>`.
- A hook that never fires while the game clearly does the action is a wrong hook, not a tuning problem:
  pick another candidate from `dev/events.json` and regenerate.

## Open items

- First playtest capture: hook fire counts per rule, parameter ranges (`eventforge analyze`), then tune.
- Intensity ladder confirmed by vest feel; add `mutex`/`cooldown_ms` if sibling hooks double-fire.
