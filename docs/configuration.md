# Configuration

All of the mod's settings are per world, on the server side. In single player they are in
`saves/<world>/serverconfig/extreme_outbreak-server.toml`; on a dedicated server in
`world/serverconfig/extreme_outbreak-server.toml`. The file is created the first time the world loads, and every
setting in it has a comment. The values below are the defaults.

## Infection

| Setting | Default | What it does |
|---|---|---|
| `biteChance` | 0.05 | Share of infected hits that are bites. A bite always infects. |
| `highlyInfectiousBiteChance` | 0.2 | The same for the two bosses. |
| `lacerationChance` | 0.15 | Share of hits that are lacerations. The rest are scratches. |

## Mutations

| Setting | Default | What it does |
|---|---|---|
| `enabled` | true | Whether infected can spawn mutated. |
| `chance` | 0.03 | Chance that an infected spawns mutated. |

## Horde nights

| Setting | Default | What it does |
|---|---|---|
| `interval` | 7 | A horde night every this many nights. 0 turns them off. |
| `waveIntervalTicks` | 1800 | Time between waves (1800 ticks is 90 seconds). |
| `waveBaseSize` | 4 | Size of the first wave, before difficulty. |
| `waveMaxSize` | 16 | Largest wave. |
| `localInfectedCap` | 40 | No wave is sent at a player who already has this many infected within 48 blocks. |
| `blocksSleep` | true | Beds refuse a horde night. |
| `streakWaveBonus` | 2 | Extra infected per wave for each horde night a player has survived in a row. |
| `bossEvery` | 3 | A boss joins every this many horde nights. 0 turns bosses off. |

## Supply drops

| Setting | Default | What it does |
|---|---|---|
| `enabled` | true | A guarded crate lands at dawn after a horde night. |
| `minDistance`, `maxDistance` | 64, 160 | How far from the player it lands. |
| `guards` | 4 | Infected guarding it. |
| `eliteStreak` | 3 | Streak of horde nights after which the crate holds better loot. |

## Encounters

Intervals are in Minecraft days of 20 minutes, on average. 0 turns that encounter off.

| Setting | Default | What it does |
|---|---|---|
| `herdInterval` | 2 | A herd of infected crossing the country. |
| `herdSize` | 12 | Herd size, before difficulty. |
| `helicopterInterval` | 5 | A helicopter that draws the infected and drops a crate. |
| `marauderInterval` | 4 | Marauders who demand supplies. |
| `marauderTribute` | 4 | How many items they want. |
| `marauderPatience` | 30 | Seconds they wait. |

## The infected

| Setting | Default | What it does |
|---|---|---|
| `vanillaLures` | true | Bells, goat horns, jukeboxes, note blocks, fireworks and explosions call the infected. |
| `doorCrowd` | 6 | How many infected together break a wooden door. 0 turns it off. |
| `fakeDeadChance` | 0.15 | Chance that an unsearched corpse gets up when opened. |
| `gutsDisguiseSeconds` | 90 | How long smeared infected flesh hides you. 0 turns it off. |

## Infested zones

| Setting | Default | What it does |
|---|---|---|
| `enabled` | true | Infected gather around a standing colony core. |
| `crowd` | 10 | How many. |
| `quietDays` | 7 | Days nothing hostile spawns near a core you cleared. |

## Vanilla mobs, farming and the world

| Setting | Default | What it does |
|---|---|---|
| `infectedFleshChance` | 0.08 | Chance that a vanilla zombie, husk or drowned drops infected flesh. |
| `undeadBurnInDaylight` | false | Whether zombies, skeletons and phantoms burn in daylight. Off by default. |
| `cropGrowthChance` | 0.5 | Crop growth speed compared with vanilla. 1 is vanilla speed. |
| `distance` (frontier) | 2000 | Buildings farther than this from spawn hold more loot and are guarded harder. 0 turns it off. |
| `stashChance` (frontier) | 0.3 | Chance that an everyday container past the frontier holds a stash. |
| `avoidIrradiatedBiomes` | true | Moves a new world's spawn out of Scorched Earth. |
| `searchRadius` | 6400 | How far that search goes. |

## Commands

All of them need operator permission.

| Command | What it does |
|---|---|
| `/extreme_outbreak hordenight` | Shows when the next horde night is. |
| `/extreme_outbreak hordenight start` / `stop` | Starts or ends one now. |
| `/extreme_outbreak encounter <herd\|helicopter\|marauders>` | Brings an encounter to you. |
| `/extreme_outbreak spawn` | Says whether the world spawn is in or too close to the wasteland. |
| `/extreme_outbreak spawn fix` | Moves the world spawn to safe ground. |

## Tags for modpacks

Which mobs are infectious, which can mutate, which weapons are loud, which biomes get which buildings and more are all
tags under `data/extreme_outbreak/tags/`, so a datapack can bring another mod's mobs or biomes into the outbreak. See
[Compatibility](compatibility.md).
