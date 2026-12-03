# Pika SMP Lobby

A command-based starter build for a floating fantasy-island spawn, designed for a Paper lobby server with Geyser (Java + Bedrock players).

## Build concept
- Floating grass-and-stone island with a layered underside
- Central plaza and fountain
- Main fantasy castle with towers
- Four small floating garden islands
- NPC locations for Survival, Crates, Shop and Information

## Important
This repository contains a build-function source, not a pre-generated Minecraft world folder. Running the function builds a starter layout in the loaded world. It does not install NPC plugins, configure a proxy, or change your existing worlds.

## Before building
1. Back up your Lobby server world.
2. Test on a copy or a fresh temporary world first.
3. Confirm your exact Java/Paper version; datapack format changes between releases.
4. Install `build-lobby.mcfunction` as a datapack function named `pika:build_lobby` using the datapack format for your Java version, then run `/function pika:build_lobby`.

The build is centered at X=0, Z=0, with the island surface around Y=120. Make sure this area is clear and inside the world border.

## Suggested NPC positions
- Survival: X=0, Y=121, Z=18
- Crates: X=12, Y=121, Z=0
- Shop: X=-12, Y=121, Z=0
- Rules / Info: X=0, Y=121, Z=-14

Configure NPCs and server-selector actions separately with your chosen NPC plugin and proxy commands.

## Compatibility
The function uses vanilla block commands and is suitable for Paper. Geyser players can see the resulting blocks. Datapack metadata must match your Java server version.
