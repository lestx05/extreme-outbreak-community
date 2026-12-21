# Installation

## What you need

- Minecraft Java Edition 1.21.1
- NeoForge 21.1.65 or newer for 1.21.1 (the latest 21.1.x build is recommended)
- Java 21. The official Minecraft launcher, the CurseForge app and the Modrinth app all bring their own.

Extreme Outbreak needs no other mods.

## With the CurseForge app

1. Create a profile for Minecraft 1.21.1 with NeoForge.
2. Search for Extreme Outbreak in the profile's mod browser and install it.
3. Play.

## By hand

1. Install NeoForge for 1.21.1 from [neoforged.net](https://neoforged.net/).
2. Download the Extreme Outbreak `.jar` from the [Files tab on CurseForge](https://www.curseforge.com/minecraft/mc-mods/extreme-outbreak/files).
3. Put it in the `mods` folder of your game directory (`.minecraft/mods` with the official launcher).
4. Start the game with the NeoForge profile.

## On a server

The mod has to be installed on the server and on every player's client, with the same version on both.

1. Install the NeoForge server for 1.21.1.
2. Put the same Extreme Outbreak `.jar` in the server's `mods` folder.
3. Start the server once. Its settings appear in `world/serverconfig/extreme_outbreak-server.toml`
   (see [Configuration](configuration.md)).

## Starting a world

Use a new world. The mod adds a biome and its own buildings, and those only generate in chunks that haven't been
generated yet. In an older world they appear only in parts of the map nobody has visited.

If your world was made with Dead Out or with a version of this mod older than 0.3.0, read the
[FAQ](faq.md#can-i-keep-my-dead-out-world) first.

## Updating

Replace the old `.jar` in `mods` with the new one; keep only one Extreme Outbreak file there. Back up your world before
updating: while the mod is in alpha, a new version can change things a world depends on. The [changelog](../CHANGELOG.md)
says when one does.
