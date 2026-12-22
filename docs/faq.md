# Frequently asked questions

## Does it work with Fabric, Forge or another Minecraft version?

No. Only NeoForge for 1.21.1, installed on both the client and the server.

## Which mods does it work with?

None are required. With [Timeless and Classics Zero](https://www.curseforge.com/minecraft/mc-mods/timeless-and-classics-zero)
1.1.8 or newer, gunshots draw the infected and suppressors shorten how far. With Veil, LambDynamicLights or an Iris
shader pack, the flashlight lights the world; without them you still see its beam. Most of the mod's rules are tags,
so a datapack can add other mods' mobs to the outbreak.

## Why don't zombies burn in the sun?

The outbreak doesn't stop at sunrise. Set `undeadBurnInDaylight = true` in the server config to get vanilla's
behaviour back.

## Why are my crops growing so slowly?

They grow at half vanilla's speed, and not at all in Scorched Earth, so scavenged food stays worth finding. Bone meal
works as usual, and `cropGrowthChance` in the server config changes the speed.

## How do I know if I'm infected?

Only plague carriers (the red infected), the bosses, spores and eating infected flesh fill the plague bar above your
health. It drains on its own; a full bar starts the infection, and the bar becomes a clock. Antibiotics hold it back
half a day, twice at most, and the experimental serum cures it if you take it before the fever.

## I died infected. Where are my items?

On the infected that got up in your place. Kill it to get everything back.

## A crate won't open and I can't break it.

A spore colony nearby has sealed it. Kill everything the colony sends and the containers open. Military and CORE
crates also need a keycard in your hand. Don't break a locked one: you lose what it holds.

## Can I use it in a modpack?

Yes, through CurseForge in your pack. Don't re-upload the file.
