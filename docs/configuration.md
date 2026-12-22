# Configuration

All settings are per world and live in one file:

- Single player: `saves/<world name>/serverconfig/extreme_outbreak-server.toml`
- Server: `world/serverconfig/extreme_outbreak-server.toml`

The file is created the first time the world loads. Close the world or stop the server, edit the file, then start it
again. When the world loads, a number outside its range is moved to the nearest limit.

To give every new world your own settings, copy the edited file into the `defaultconfigs` folder next to `mods`. Worlds
that already have their own file keep it.

Times are in ticks (20 ticks is one second) or in Minecraft days of 20 minutes. Chances go from 0 (never) to 1
(always), so 0.2 means one time in five. Names starting with `#extreme_outbreak:` are tags that a datapack can change.

The mod is in alpha and these numbers aren't final. If a default feels wrong, say so in an
[issue](../../../issues/new?template=feature_request.yml).

## infection

Only plague carriers, the bosses, spores and infected flesh fill the plague bar. The bar holds 100 points and loses one
every 6 seconds. When it fills, the infection starts. A sealed suit halves what each hit adds.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `carrierHit` | 22 | 0 to 100 | Points a plague carrier's hit adds. |
| `bossHit` | 35 | 0 to 100 | Points added by a hit from a mob in `#extreme_outbreak:highly_infectious` (the bosses). |
| `lacerationChance` | 0.2 | 0 to 1 | Chance that a hit from any infected leaves a bleeding cut. It bleeds until you bandage it. |

## mutations

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | true | | Turns plague carriers on or off. |
| `carrierChance` | 0.05 | 0 to 1 | Chance that an infected spawns as a carrier. Guards of a colony core are always carriers. |
| `infestedCarrierChance` | 0.3 | 0 to 1 | The same chance for infected that gather around a colony core. |
| `carrierFleshChance` | 0.5 | 0 to 1 | Chance that a carrier killed by a player drops infected flesh. Looting adds to it. |

## hordeNights

Players get a warning at noon and can't sleep through a horde night.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `interval` | 7 | 0 to 100 | A horde comes every this many nights. 0 turns hordes off. |
| `waveIntervalTicks` | 1800 | 200 to 12000 | Time between waves. 1800 is 90 seconds. |
| `waveBaseSize` | 4 | 1 to 64 | Infected in a wave before difficulty is applied. |
| `waveMaxSize` | 16 | 1 to 128 | The most infected one wave can have. |
| `localInfectedCap` | 40 | 1 to 256 | A player who already has this many infected within 48 blocks gets no new wave. |
| `blocksSleep` | true | | Set to false to allow sleeping through a horde night. |
| `streakWaveBonus` | 2 | 0 to 16 | Extra infected per wave for each horde night in a row the player survived. Dying or leaving during a horde resets the streak. `waveMaxSize` still applies. |
| `bossEvery` | 3 | 0 to 100 | Every this many horde nights the last wave brings a boss. Every third boss is the Hivehead, the others are the Broodknot. 0 turns it off. |
| `killsForReward` | 10 | 0 to 1000 | Horde mobs that have to die within 48 blocks of a player for the night to count: supply crate and a longer streak. Players fighting together share the count. Short nights ask for fewer. 0 asks for none. |

## vanilla

Which vanilla mobs join in is set by the entity tags `#extreme_outbreak:infected`, `hears_noise`, `hostiles`,
`can_mutate` and `common_infected`.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `undeadBurnInDaylight` | false | | Set to true and zombies, skeletons and phantoms burn in the sun again, like in vanilla. |

## farming

| Setting | Default | Range | What it does |
|---|---|---|---|
| `cropGrowthChance` | 0.5 | 0 to 1 | How fast crops grow compared to vanilla. 0.5 is half speed and 1 is vanilla. Bone meal isn't affected. Crops never grow in biomes tagged `#extreme_outbreak:blights_crops` (Scorched Earth). |

## frontier

Buildings far from the world spawn have better loot and more guards.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `distance` | 2000 | 0 to 30000 | Blocks from spawn where the frontier starts. Colony cores there send two extra guards and an elite. 0 turns it off. Only applies to chunks generated after you change it. |
| `stashChance` | 0.3 | 0 to 1 | Chance that a cupboard, fridge, backpack or supply chest past the frontier is a survivor's stash with better supplies. |

## worldSpawn

These only run once, when the world is created.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `avoidIrradiatedBiomes` | true | | Moves the spawn if a new world starts in Scorched Earth (biomes tagged `#extreme_outbreak:no_player_spawn`), where you'd take radiation right away. |
| `searchRadius` | 6400 | 128 to 30000 | How far to look for a safe spot, in blocks. |

## supplyDrops

The morning after a horde night, a guarded crate lands near each group that fought, and they're told where.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | true | | Turns the crates on or off. |
| `minDistance` | 64 | 16 to 512 | Closest a crate lands, in blocks. |
| `maxDistance` | 160 | 16 to 1024 | Farthest a crate lands, in blocks. |
| `guards` | 4 | 0 to 32 | Infected guarding each crate. |
| `eliteStreak` | 3 | 0 to 100 | A player on a streak of at least this many horde nights gets a crate with elite loot. 0 turns it off. |

## infected

| Setting | Default | Range | What it does |
|---|---|---|---|
| `vanillaLures` | true | | Bells, goat horns, jukeboxes, note blocks, fireworks and explosions draw the infected, like radios do. |
| `doorCrowd` | 6 | 0 to 64 | How many infected it takes together to break a wooden door. Which mobs count is the tag `#extreme_outbreak:breaks_doors_in_crowds`. 0 turns it off. |
| `fakeDeadChance` | 0.15 | 0 to 1 | Chance that a corpse gets up when you search it for the first time. 0 turns it off. |
| `gutsDisguiseSeconds` | 90 | 0 to 3600 | How long smearing infected flesh on yourself hides you from the infected. 0 turns it off. |
| `nippersClimb` | true | | Nippers climb walls like spiders, and come in numbers for a player the rest of a horde can't reach. |

## specials

Each special infected punishes one habit, and you hear it before you see it. A director keeps their numbers low. Which
mobs count as specials is the tag `#extreme_outbreak:specials`, and screamers count too.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `director` | true | | Applies the limits below. A natural spawn that would go over them doesn't happen. A horde, herd or infested zone sends a Shuffler instead. |
| `radius` | 64 | 8 to 256 | Blocks around a spawn spot where specials are counted. |
| `maxNearby` | 3 | 0 to 64 | Specials of any kind allowed in that radius. |
| `maxPerKind` | 1 | 0 to 64 | Specials of the same kind allowed in that radius. |
| `hordeMaxNearby` | 4 | 0 to 64 | `maxNearby` during a horde night. |
| `hordeMaxPerKind` | 2 | 0 to 64 | `maxPerKind` during a horde night. |
| `shortfuseDeathBlast` | true | | A Shortfuse you kill still explodes a moment later. The blast doesn't break blocks. |
| `gobberAcidPools` | true | | A Gobber's spit leaves a pool of acid where it lands. |
| `sealskinSporeBurst` | true | | A Sealskin releases a cloud of spores when it dies. |
| `lurkerPounce` | true | | A Lurker jumps on you from a few blocks away and pins you down. Hitting it makes it let go. |
| `lurkerPinTicks` | 40 | 1 to 200 | Longest a Lurker can hold you down. 40 is 2 seconds. |
| `shellbackCharge` | true | | A Shellback charges in a straight line and gets dazed if it hits a wall. |
| `shellbackExposedDamage` | 3.5 | 1.5 to 10 | Melee damage multiplier from behind while a Shellback is dazed. From behind it's normally 1.5. |
| `wreckerThrows` | true | | A Wrecker throws rubble at a player it can't reach. |
| `screamerChance` | 0.02 | 0 to 1 | Chance that a common infected (`#extreme_outbreak:can_scream`) spawns as a screamer, whose scream calls the others. 0 turns them off. |

## infestedZones

While a building's colony core stands, the streets around it stay full of infected. Destroying the core clears them.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `enabled` | true | | Turns infested zones on or off. |
| `crowd` | 10 | 1 to 64 | Infected that gather around a core while a player is nearby. |
| `quietDays` | 7 | 0 to 1000 | Days that nothing hostile spawns on its own within 48 blocks of a destroyed core. Horde nights and encounters still happen. 0 turns it off. |

## encounters

Random events, about once every this many days on average. Only time spent by a player in the Overworld counts.
Nothing comes during a horde night, on Peaceful or with `doMobSpawning` off. An interval of 0 turns that event off.

| Setting | Default | Range | What it does |
|---|---|---|---|
| `herdInterval` | 2.0 | 0 to 1000 | A herd of infected walks past a player. |
| `herdSize` | 12 | 1 to 64 | Infected in a herd before difficulty is applied. |
| `helicopterInterval` | 5.0 | 0 to 1000 | A helicopter flies over during the day. Its noise draws the infected and it drops a supply crate. |
| `marauderInterval` | 4.0 | 0 to 1000 | Marauders show up during the day and demand supplies. If you don't pay, they attack. |
| `marauderTribute` | 4 | 1 to 64 | How many items from `#extreme_outbreak:marauder_tribute` they want. |
| `marauderPatience` | 30 | 1 to 600 | Seconds they wait before attacking. |
