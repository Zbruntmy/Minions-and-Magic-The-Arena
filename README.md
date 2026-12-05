# Minions & Magic: The Arena

A browser arena roguelite set in the world of the Minions & Magic card game. You play a mancer fighting through 50 waves, building your power with upgrades, masteries, mutations and boss boons, then spending Gilded Clout in the Mancer Tower for permanent progress.

Current build: **v0.8 (Phase 3: Relics and the Death Knight)**. Pyromancer is the only playable mancer so far.

## Play

Open `index.html` in any modern browser. No install, no server. Works offline.

- **Desktop:** WASD to move, mouse to aim, hold left click for your primary spell, right click or E for Combust, Space for Flame Step, P or Esc to pause, T to toggle aim assist.
- **Phone or tablet:** play sideways. Left thumb moves, right thumb aims and fires, buttons for Combust and Step.

Progress (Gilded, unlocks, run history) is saved in the browser you play in. Use **The Ledger** in the Mancer Tower to copy a save code and load it on another device.

## Tuning the game

Every balance number lives near the top of `index.html`:

- `CONFIG`: player stats, spells, Burn, enemies, bosses, waves, economy
- `UPGRADES`, `MASTERIES`, `MUTATIONS`, `BOONS`: the run's power-up pools
- `SHOP`, `WAGERS`, `PERKS`: merchant wares, bets and Tower upgrades

Change a number, save, refresh. Dev keys (on while `CONFIG.dev` is `true`): K clears the wave, B skips to the next boss, G toggles god mode. Runs that use dev keys don't save records.

## Design

The living design document is the **M&M Arena Design Sheet** in Google Drive (roadmap, spells, upgrades, masteries, mutations, boons, shop, relics, enemies). The version history is in [CHANGELOG.md](CHANGELOG.md).

## Status

Private work in progress. All rights reserved.
