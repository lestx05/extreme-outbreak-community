# Compatibility

## Versions

Extreme Outbreak runs on Minecraft 1.21.1 with NeoForge 21.1.65 or newer. There are no Fabric, Forge or other
Minecraft versions, and none are planned for now.

It has to be installed on both the client and the server. A client without the mod can't join a server that has it.

## Mods it works with on purpose

| Mod | What changes |
|---|---|
| [Timeless and Classics Zero](https://www.curseforge.com/minecraft/mc-mods/timeless-and-classics-zero) (TaCZ) 1.1.8+ | Every gunshot is noise that draws the infected, out to the distance TaCZ plays it at (48 blocks at most). Suppressors shorten it. |
| Ultimate Car Mod | A moving car is noise out to 32 blocks, like a moving minecart. An idling engine makes none. |

Neither is required. Without them nothing changes.

## Vanilla mobs

Zombies, husks, drowned and zombie villagers count as infected: their bites infect, they come to noise and they can
drop infected flesh. Zombies and husks can spawn mutated. By default the undead don't burn in daylight
(`undeadBurnInDaylight` in the [config](configuration.md)).

## Bringing in other mods' content

Most of the rules are data-driven tags, so a datapack can add another mod's mobs, items or biomes without code:

| Tag | Use |
|---|---|
| `extreme_outbreak:infected` | Mobs that belong to the outbreak |
| `extreme_outbreak:infectious` / `highly_infectious` | Mobs whose hits leave infecting wounds |
| `extreme_outbreak:can_mutate` | Mobs that can spawn mutated |
| `extreme_outbreak:hears_noise` | Mobs that come to noise |
| `extreme_outbreak:breaks_doors_in_crowds` | Mobs that break wooden doors in a crowd |
| `extreme_outbreak:drops_infected_flesh` | Mobs that drop infected flesh |
| `extreme_outbreak:hostiles` | Mobs the camera flash blinds and that stay out of cleared zones |
| `extreme_outbreak:not_fooled_by_guts` | Mobs the guts disguise doesn't fool |
| `extreme_outbreak:loud_vehicles` (entity) | Vehicles that make noise while moving |
| `extreme_outbreak:loud_weapons` (item) | Weapons whose hits make noise |
| `extreme_outbreak:light_sources` (item) | Held items that give you away in the dark |
| `extreme_outbreak:marauder_tribute` (item) | What marauders accept |
| `extreme_outbreak:has_structure/<id>` (biome) | Biomes each building generates in |
| `extreme_outbreak:blights_crops` (biome) | Biomes where crops don't grow |
| `extreme_outbreak:no_player_spawn` (biome) | Biomes a new world won't put its spawn in |

## Known conflicts

None reported yet. If you find one, [report it](../../../issues/new?template=compatibility_issue.yml). A report that
names the smallest set of mods that still shows the problem is the one that gets fixed first.

Mods that change zombie AI, mob spawning or world generation are the likeliest to clash, because the mod changes the
same things.
