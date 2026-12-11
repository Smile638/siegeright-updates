# SiegeRight online updates

The game downloads `balance.json` from this repository every time it starts:
https://raw.githubusercontent.com/Smile638/siegeright-updates/main/balance.json

## Change a unit's stats (no reinstall)

1. Edit `balance.json` (on github.com, click the file, then the pencil icon).
2. Change the numbers you want, for example `"range": 219.0` for Ranged.
3. Raise `"version"` by 1 (shown in the corner of the game's menu as "Balance vN").
4. Save (commit). Players get it the next time they start the game.
   GitHub can take up to about 5 minutes to serve the new file.

You can change: `base_hp`, `start_money`, `income`, `max_money`, shop prices in
`unlock_cost`, and any unit's `cost`, `hp`, `dmg`, `range`, `speed`, `rate`,
`cooldown`. Unit-specific numbers:

- `halberd` (Pointy Pete): `charge_speed` (run speed when spawned) and
  `charge_mult` (first hit = dmg x this).
- `mage` (Desk Jockey): `heal`, `heal_radius`, `debuff_time` (seconds an enemy stays
  hacked), `debuff_dmg`, `debuff_speed` and `debuff_taken` (a hacked enemy deals
  dmg x debuff_dmg, moves at speed x debuff_speed and takes damage x debuff_taken).

The keys use the units' code names: `pawn` = Pummel Pete, `tank` = Mr. Fridge,
`ranged` = Pebble Pete, `damage` = Sir Swingsalot, `halberd` = Pointy Pete,
`mage` = Desk Jockey. Anything else is ignored.
A mistake in a value is ignored too, rather than breaking the game.

## Ship a new build (code changes, new units)

Run `tools/publish_update.ps1` from the game's project folder:

- `tools/publish_update.ps1 -Notes "what changed"` makes a small patch. PC players
  download it automatically and get it after restarting the game.
- `tools/publish_update.ps1 -Full -Notes "what changed"` makes a complete new
  download, for when a patch isn't enough. Older copies show a Download button.

The script uploads the build as a release here and updates `update.json`, which
the game checks at startup. Once the game is on Steam, Steam installs new builds
automatically.
