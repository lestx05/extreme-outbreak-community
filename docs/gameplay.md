# Gameplay guide

How the mod's systems work, in the order you're likely to run into them. Numbers are the defaults; most can be changed
in the [config](configuration.md).

## The first days

You start outside Scorched Earth, the irradiated wasteland. Your first trips are into houses, cafés, gas stations and
pharmacies. Cupboards, fridges, corpses, trash cans and abandoned backpacks hold food, cloth, simple medicine and
improvised weapons: bats, kitchen and butcher knives, wrenches and fire axes. Some abandoned props can be taken apart for
parts, and empty cans can be recycled.

The mod adds no ores. Iron, copper and gold come from vanilla mining; steel is an iron ingot with coal or charcoal.

Crops grow at half speed and the undead don't burn in daylight, so the early game is about what you can find.

## Noise and light

The infected stand idle until something calls them. Sprinting, holding a light in the dark, hitting with a loud weapon,
breaking blocks and coughing all make noise. So do bells, goat horns, jukeboxes, note blocks, fireworks and explosions.
Rain shortens how far noise carries and a thunderstorm shortens it more.

The infected walk to the sound, not to whoever made it. A bell rung on the far side of town, or wired to redstone,
pulls a street's worth of infected away from where you want to go.

Crouching and quiet weapons make no noise. With Timeless and Classics Zero installed, gunshots are noise too, and a
suppressor shortens them.

**Guts disguise.** Crouch and use infected flesh to smear it on. For 90 seconds the infected take you for one of them,
even up close. Running, water, rain or drawing blood ruins it, and it never works on bosses, on the living or on a
horde night.

## Wounds and infection

Every damaging hit from the infected leaves a wound:

| Wound | How often | Chance to infect | Bleeds |
|---|---|---|---|
| Scratch | most hits | 7% | no |
| Laceration | 15% | 25% | yes |
| Bite | 5% (20% from bosses) | always | yes |

Bandages stop the bleeding. Bleeding never takes you below two hearts on its own.

An infection has no icon and no message. It incubates quietly, then brings tiredness, then nausea with a cough that
gives you away, then a fever that drains your health. The edges of the screen dim, turn green and pulse red as it goes.
The whole thing takes two to three in-game days and ends in death.

- **Antibiotics** delay it by half a day, up to two doses per infection. They don't cure it.
- **Experimental serum** cures it if you take it before the fever. During the fever it only eases it. Serum is rare.
- Milk and totems do nothing for it.

If you die infected, you get back up as an infected under your own name, wearing your armour and holding your weapon.
Your items stay on it rather than dropping, so you'll have to fight yourself to get them back.

A full hazmat suit or a powered exoskeleton stops half of the infected's hits from breaking the skin.

## The mobs

| Mob | What it does |
|---|---|
| Shuffler | The common infected. A corpse that nobody has searched is sometimes a Shuffler lying still. |
| Greencoat | A fallen soldier. Breaks doors, sometimes carries a military keycard. |
| Sealskin | A decontamination worker in a suit. Carries filters. |
| Gobber | Spits acid from range. |
| Lurker | Invisible in the dark. The camera's flash reveals it. |
| Wrecker | Breaks doors fastest and tears through weak walls. Too big for a normal doorway. |
| Shellback | Shrugs off blows from the front and takes extra damage from behind. A steel sledgehammer caves its front in. |
| Shortfuse | Lights its fuse when you're within 3 blocks. Kill it first and it doesn't go off. |
| Nipper | Small and fast. The Broodknot calls them. |
| Holdout | Living survivors on patrol. They fight the infected and the marauders, not you. |
| Marauder | Living survivors who take from others. See Encounters. |
| Cleaner | CORE's black ops. Fights you and the infected alike. |
| Hivehead | Boss. A fast, feral crawler that pounces and pins. |
| Broodknot | Boss. Releases waves of parasites as it is hurt. |

About 3% of the infected spawn **mutated**: armored, swift, regenerating, toxic, volatile or, rarely, an alpha. Their
name and colour show which. Mutated infected give more experience and can drop blueprint fragments.

## Doors

Who gets through a closed door depends on the mob, not on the difficulty. Wreckers, Shellbacks, Greencoats and the
bosses smash wooden doors while chasing you. The living open them. Any other infected alone is stopped by a door, but
six pressed together will break it in. Iron doors hold against all of them.

## Horde nights

Every seventh night, a carried radio warns you at noon and a horn sounds at dusk. A wave arrives every 90 seconds, each
larger than the last. Being underground doesn't help: waves find their way to you. Beds won't skip the night.

Survive until dawn and a guarded supply crate lands 64 to 160 blocks away, marked by a signal fire. Each horde night
survived in a row adds to the next one's waves and, after three, improves the crate. Dying or leaving resets the streak.

Every third horde night, the radio warns that something big is coming, and a boss joins the last wave.

`/extreme_outbreak hordenight` tells you when the next one is.

## Encounters

Between horde nights, things turn up on their own:

- **A herd** (about every 2 days): a dozen infected walk past 16 blocks away. Get out of sight and they keep walking.
  If one notices you, they all come.
- **A helicopter** (about every 5 days, by day): you hear it but don't see it. Every infected near its path follows it,
  and it drops a supply crate somewhere past you.
- **Marauders** (about every 4 days, by day): two to four survivors want 4 items such as tinned food, medicine,
  batteries or gold within 30 seconds. Pay and they leave. Refuse, run or hit one and they attack.

## Towns and buildings

Towns grow out of a crossroads or a military checkpoint, with streets, lamps, bus stops, wrecked cars and a roadblock
at the edge. Standalone buildings include cafés, coffee shops, pharmacies, farmhouses, modern houses, gas stations,
lighthouses, abandoned camps, overgrown houses and a containment complex. Each comes intact, barricaded by survivors
who held out, or collapsed.

Buildings far from the world spawn (2,000 blocks by default) hold more and are defended harder.

**Colony cores.** Many buildings have a spore colony at their heart. While it stands, the containers around it are
sealed: they can't be opened, broken or emptied with hoppers. When you come within 14 blocks the core sends the
building's own residents after you. Kill all of them and the core stops breathing spores, every container gets its
loot back, and for 7 days nothing hostile spawns nearby on its own.

## Keycards, crates and blueprints

Military crates need a military keycard and CORE classified crates a CORE access keycard. Opening one for the first time
uses a charge, sets off an alarm and brings a horde; a CORE crate also brings two Cleaners. After that it stays open.

Keycards are found on soldiers and in containers, or made: a blank keycard and a circuit board give a military keycard.
Recharge them on an anvil.

Weapon recipes need a blueprint, which comes back from each craft one use worse and falls apart after four. Blueprint
fragments come from mutated infected, bosses and crates, and craft into a blueprint of the tier you choose.

## Scorched Earth and radiation

The wasteland covers part of the overworld's dry, inland land. Everything in it is irradiated, at three levels:

| Level | Where | Dose |
|---|---|---|
| Dust | Anywhere in Scorched Earth | 1 a second |
| Black rain | Rain that reaches you in Scorched Earth | 2 a second |
| Hot zone | Within 16 blocks of a CORE cache | 8 a second |

Each piece of the hazmat suit keeps out a quarter, so only the full suit keeps everything out. The helmet slot needs a
respirator with filter left: a gas mask or the hazmat helmet. Filters run down while they work. A full hazmat suit
seals it, so filters last longer.

The radiological blocker halves what gets through for three minutes. Radiation turns your hearts glowing green and a
gauge above your health shows the dose. Once you're clear or protected it drains away.

The wasteland is where uranium, titanium and CORE keycards are, and where both bosses live.

## Spores

Spore colonies grow in small patches and inside many buildings. Five unprotected seconds within 4 blocks of one, with a
clear line to your face, start an infection. Any respirator with filter left protects you. Breaking a colony removes it.

## Armour and gear

| Set | Use |
|---|---|
| Combat armour | Protection for fighting. |
| Hazmat suit | Keeps out radiation and spores. |
| Forest camouflage | Crouching in vegetated biomes halves how easily the infected see you, as long as you aren't holding a light. |
| Exoskeleton | Speed and jump, powered by batteries, energy batteries or a Fulguria cell. |

Night vision goggles work in the dark and run on their own battery; recharge them with batteries on an anvil.

A radio picks up signals and gives the heading and rough distance to the next lead: a gas station, a lighthouse,
the containment complex, a CORE cache or a boss's lair. It also draws the infected to it.
The camera's flash stuns the infected in front of you and reveals Lurkers.

## Advancements

The Extreme Outbreak advancement tab has 22 goals that follow the path from scavenging to steel, keycards, the hazmat
suit, Scorched Earth, the bosses and the exoskeleton. Reaching them shows the relevant recipes in the recipe book.
