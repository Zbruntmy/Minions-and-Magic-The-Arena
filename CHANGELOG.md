# Changelog

## v0.12: Sound and test profiles
- Sound effects, all synthesized by the game (no audio files): spells, hits, crits, kills, Combust and blasts, Flame Step, getting hurt, Gilded pickups, relic drops, boss arrivals and deaths, wave clears, ultimates, menu clicks and game over.
- Volume button on the title screen and pause menu (Off, 30%, 60%, 100%). M mutes during a run. Every sound's loudness is tunable under `CONFIG.sound` (and in the Dev screen).
- Dev screen test profiles: Fresh player, Mid (wave 30, half perks, two relics) and Maxed out (everything unlocked and levelled). Your real save is copied aside first and comes back with "Restore my save". The title screen shows when a test profile is active.

## v0.11.1: Dev screen in the Tower
- The Ledger now has an "Open the Dev screen" button, so you can tune between runs without going back to the title.
- Run history shows Whip for Flame Whip runs.

## v0.11: Phoenix Rebirth
- Third ultimate, Phoenix Rebirth. Soar for 1.5s (untouchable, a landing circle follows your cursor), then dive. The blast detonates every Burn stack it hits like Combust and heals you per enemy caught.
  - Lv1: 180 blast, 2 HP per enemy. Lv2: 220 blast, leaves a ring of fire, 3 HP. Lv3: 260 blast, survivors are re-ignited with 4 Burn, 4 HP.
- Same costs as the other ultimates. Numbers live in `CONFIG.ultimates.phoenix` (and in the Dev screen).
- The Altar now fits all three ultimates in one row.

## v0.10: Ultimates and new spells (Phase 4)
- Ultimates on R or F (Ult button on touch). 90s recharge, runs start half charged, kills shave 0.5s off (bosses 5s). Unlock and level them at the Mancer Altar.
  - Overdrive: your attack fires extra primary spells at once and a burning aura scorches everything around you. Lv1 primary + 1 more for 6s, Lv2 all three for 8s, Lv3 10s, wider aura, borrowed spells +50%. Borrowed spells also get +10% per Barrage card.
  - Fire Fiend: summon a fiend at your cursor. Every enemy goes after it, it claws and burns them, then explodes. If you would die while it's up, it dies instead and you keep 20% HP. Lv2 hurls firebolts and lasts longer, Lv3 taunts bosses and blasts much harder.
- Ashen Hearts: new item, 1 per wave-50 boss kill. Unlock costs 1 Heart + 20 Gilded, level 2 costs 2 + 40, level 3 costs 3 + 60.
- New merchant ware, Ember Kindling: spend clout to charge your ultimate by 30s (only shows with an ultimate equipped).
- Three new spells, learned by clearing wave 50 (saves that already cleared get them right away). Equip them at the Grimoire Stand.
  - Flame Whip (primary): cracks a wide fiery arc in front of you. Cards: Long Lash, Wide Crack, Snap, Backlash. Mutations: Scourge, Searing Lash.
  - Dragon's Breath (power): breathe a steerable fire cone for 1.8s. Cards: Wyrm Lungs, Wide Maw, Scalding Breath, Smoldering Air. Mutations: Dragon's Roar, Wyrmfire (boss only).
  - Flame Trap (power): throw traps that arm and erupt when enemies step close, up to 3 at once. Cards: Trapper, Wide Snare, Packed Cinders, Chain Reaction. Mutations: Cluster Mines, Tar Pit.
- The Blight-Censer now works with every power spell, not just Combust.
- Dev screen: new quick buttons for +1 Ashen Heart and unlocking all spells.
- The Death Knight's IMMUNE text no longer piles up.

## v0.9: Dev screen
- New Dev screen, on the title screen and the pause menu. Every number in CONFIG and every relic level value can be edited live, with search and a "changed only" filter. Changed values glow gold and show what they were.
- Edits persist in their own browser slot (not your save). One button restores every default; each row has its own reset.
- 3 named presets: save the current changes into a slot, load them back later.
- "Copy changes as text" gives a short list you can paste back to me to make the new defaults, or paste in to load.
- Quick tools: +50 Gilded, max all relics, unlock Ray, and start a test run at any wave (records are off for test runs).

## v0.8: Relics and the Death Knight (Phase 3)
- 9 relics, 3 per boss. Each has a strong effect and a real drawback. Equip them at the Mancer Altar (1 slot, up to 3 with the Gilded Vendor's slot perk).
  - Bone Colossus: Phylactery Fragment, Crown of the Undying, Shroud of the Grave-Lord.
  - Ember Knight: Crucible Gauntlets, Gilded Pavise, Cinder-Spur Boots.
  - Death Knight: Runeblade Hilt, Soul-Render Greaves, Blight-Censer.
- Relics level up with copies: 1 copy for level 1, 3 for level 2, 6 for level 3. A copy of a maxed relic gives 3 Gilded.
- Drops: your first kill of each boss always drops a relic. After that each kill has a chance that grows by 33% every time you miss, and resets when one drops. The Ember Knight's wave-20 retreat counts as a kill.
- New rare boss, the Death Knight: 10% chance to replace any boss from wave 20. Comes with two Grave Guards, cleaves up close and drops purple marks on you that explode. At 66% and 33% HP he turns immune and raises an army; kill it (or wait 15s) to break his ward.
- HUD shows relic status (Phylactery charges, Bone Ward, Dread, Spur recast). The end screen lists relics found.
- All new numbers live in `CONFIG.deathKnight`, `CONFIG.relic*` and the `RELICS` block.

## v0.7: Enemies (Phase 2)
- Armor: every hit loses a flat amount of damage (at least 20% always gets through). Burn, fire zones and beams count as 2 hits per second. Molten Rounds ignores armor.
- New enemies: Armored (wave 6), Ranger (wave 5, circles you and leads its shots), Jumper (wave 8, telegraphed leap), Shieldbearer (wave 11, front shield, aim and charge, stunned after).
- From wave 10, half of Casters lead their shots.
- Empowered elites from wave 12: Warded, Hasted, Volatile or Regenerating. Elite chance rises to 4% from wave 25.
- Bosses: Colossus II summons Armored. Colossus III fires a second burst ring and summons Empowered elites plus Menders. Ember Knight II chains two dashes ending in a slash and has armor.

## v0.6: Builds (Phase 1)
- New upgrade pool with rarity tiers (Common, Rare, Epic) that shift toward rarer cards in later waves.
- Upgrades only appear for equipped spells.
- Masteries: Pyre, Barrage, Detonation, Blink and Hearth unlock bonuses at 3 and 5 cards, and a specialization choice at 7.
- Spell mutations (11 for Firebolt, Scorching Ray and Combust), one per spell per run.
- Bosses give 2 Boons + 1 Mutation instead of a normal upgrade. Boon pool expanded to 8.
- Merchant offers one mutation per visit, one purchase per run.
- Relic slots can be bought at the Tower (relics themselves come in Phase 3).
- Healing nerfed: Draught 35%, Second Wind 25%, Ember Leech every 5 kills, Tough Hide +20. Kindled Might now +10% per pick.

## v0.5: Touch controls
- Twin-stick touch controls, Combust and Step buttons, pause button, Tower Use button.
- Aim assist turns on automatically for touch players.

## v0.4.1: Balance
- Wager stakes capped (fixed the compounding clout glitch).
- Scorching Ray nerfed; Searing and fire-rate bonuses count for less on the Ray.
- Tough Hide capped; filler picks when upgrades run out. Steeper enemy HP after wave 30.
- Spell-specific Boons, including Prism Ray and Overcharge.

## v0.4: Grimoire
- Scorching Ray unlockable as an alternate primary.
- New enemies: Mender, Splitter, Volatile.
- Damage-by-source breakdown, run history and record splits in the Ledger.

## v0.3: Mancer Tower
- Walkable lobby with the Gilded Vendor, Mancer Altar, Grimoire and Ledger.
- Permanent perks bought with Gilded.
- Cinder the Ember Sprite pet with 5 levels.
- Save codes for moving progress between devices. Softer shop price growth.

## v0.2.1
- Kindled Might made additive, ward bars, unpause countdown, Boss Boons, percentage wagers.

## v0.2
- Aim assist, Warded enemies, Gilded Clout, 50 waves with bosses every 10.
- Bone Colossus tiers with chained charges, the Ember Knight rival, checkpoints.

## v0.1
- First playable: Pyromancer with Firebolt, Combust and Flame Step, 10 waves, upgrades, merchant and wagers, Bone Colossus boss.
