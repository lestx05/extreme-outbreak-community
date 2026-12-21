# Frequently asked questions

## What happened to Dead Out?

The CurseForge project that used to be Dead Out is now Extreme Outbreak. Extreme Outbreak replaces it; the old
files stay in the project's file list for anyone who still plays them.

## Can I keep my Dead Out world?

No. Extreme Outbreak uses a different mod id (`extreme_outbreak`), so a world made with Dead Out, or with a version of
this mod older than 0.3.0 (then called Zombie Extreme), loses the mod's blocks, items, mobs and saved progress when it
loads. Start a new world, or keep playing the old one with the old version.

## Does it work on servers?

Yes. Install it on the server and on every player's client.

## Does it work with Fabric, Forge or another Minecraft version?

No. Only NeoForge for 1.21.1.

## Why don't zombies burn in the sun?

The outbreak doesn't stop at sunrise. If you want vanilla's behaviour back, set `undeadBurnInDaylight = true` in the
[server config](configuration.md).

## Why are my crops growing so slowly?

They grow at half vanilla's speed by default, and not at all in Scorched Earth, so food you scavenge stays worth
looking for. Bone meal works as usual. `cropGrowthChance` in the config changes it.

## How do I know if I'm infected?

Nothing tells you directly. Watch for the wound you got, then for tiredness, nausea and fever over the following days;
the edges of the screen change with each. Antibiotics hold the infection back half a day, and the experimental serum
cures it if you take it before the fever starts.

## I died infected. Where are my items?

On the infected that got up in your place. It wears your armour, holds your weapon and carries the rest. Kill it to
get everything back.

## A crate won't open and I can't break it.

It is sealed by a colony core nearby: a spore colony that sends infected while you're close. Kill everything it sends
and the containers it guards open. Military and CORE crates also need a keycard.

## Can I use it in a modpack?

Download it through CurseForge in your pack; don't re-upload the file. If you need something else, ask in a
[suggestion](../../../issues/new?template=feature_request.yml).

## Where is the source code?

The source code is private. This repository holds the documentation and the issue tracker.
