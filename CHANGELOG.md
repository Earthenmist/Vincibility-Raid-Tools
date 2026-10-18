# Vincibility Raid Tools 1.0.2-Release

Hotfix for 1.0.1-Release.

## Changes

- None.

## Fixes

- **Auras:** fixed "AddOn tried to call the protected function" errors in raids on 12.1.5. Aura sounds and the debuff displays now wait while Blizzard blocks these changes, such as during a boss encounter even when you are dead or out of combat, and catch up within a couple of seconds afterwards. Sounds already set up keep playing while they wait.
- **Auras:** aura sounds use 12.1.5's sound throttle setting, so a sound repeats at most once a second.

## Known issues

- Per-boss lists for The Venomous Abyss apply on Heroic with an English client (Kith'ix in any language); elsewhere the Every boss list applies.
- Still awaiting in-game confirmation: BigWigs-only and no-boss-mod setups.
