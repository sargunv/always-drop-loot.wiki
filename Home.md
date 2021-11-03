## Summary

In vanilla, mobs only drop experience and/or rare loot when killed by a player, not when killed by their environment. With this mod, mobs will always drop experience orbs and loot, regardless of cause of death. This is useful for people who like to build passive mob farms and such.

## Installation

Requires Fabric Loader and Fabric API.

## Configuration

Since MC 1.17.1, the mod config screen has been replaced with gamerules in order to allow configuration per world.

If you have cheats disabled in your world, you can temporarily get cheat permissions to edit gamerules by opening your world to LAN.

Control XP drops:
* `/gamerule always-drop-loot:alwaysDropXp true`: (mod default) mobs will always drop XP regardless of how they died.
* `/gamerule always-drop-loot:alwaysDropXp false`: vanilla behavior; mobs will only drop XP if killed by a player.

Control loot drop player condition:
* `/gamerule always-drop-loot:lootDropMode ALWAYS_AS_PLAYER`: (mod default) the `minecraft:killed_by_player` loot condition always passes, regardless of whether the mob was killed by a player.
* `/gamerule always-drop-loot:lootDropMode NEVER_AS_PLAYER`: the `minecraft:killed_by_player` loot condition always fails, regardless of whether the mob was killed by a player.
* `/gamerule always-drop-loot:lootDropMode VANILLA`: vanilla behavior; the `minecraft:killed_by_player` loot condition passes if the mob was killed by a player
* `/gamerule always-drop-loot:lootDropMode VANILLA_INVERSE`: opposite of vanilla behavior; the `minecraft:killed_by_player` loot condition passes if the mob was NOT killed by a player