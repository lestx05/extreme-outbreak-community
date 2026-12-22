# Installation

There is no file to download right now. These steps are for the next alpha, which will be on the
[CurseForge page](https://www.curseforge.com/minecraft/mc-mods/extreme-outbreak).

You need Minecraft Java Edition 1.21.1, NeoForge 21.1.65 or newer for 1.21.1, and Java 21 (the official launcher and
the CurseForge app bring their own). No other mods are required.

## On your computer

1. Install NeoForge for 1.21.1 from [neoforged.net](https://neoforged.net/), or create a 1.21.1 NeoForge profile in
   your launcher.
2. Download the Extreme Outbreak `.jar` from the [Files tab on CurseForge](https://www.curseforge.com/minecraft/mc-mods/extreme-outbreak/files/all?showAlphaFiles=show).
   Alpha versions are hidden at first: turn on "Show alpha files" if the list is empty. The CurseForge app's search
   doesn't show them, so use the website.
3. Put it in the `mods` folder of that profile (`.minecraft/mods` with the official launcher) and start the game.

## On a server

Install the NeoForge server for 1.21.1 and put the same `.jar` in its `mods` folder. Every player needs the same
version on their client. The settings appear in `world/serverconfig/extreme_outbreak-server.toml` after the first
start, and [configuration](configuration.md) explains each one.

## Worlds and updates

Use a new world. The mod's biome and buildings only generate in chunks that haven't been generated yet.

To update, replace the old `.jar` with the new one and keep only one Extreme Outbreak file in `mods`. Back up your
world first: while the mod is in alpha, a version can change things a world depends on, and the
[changelog](../CHANGELOG.md) says when one does.
