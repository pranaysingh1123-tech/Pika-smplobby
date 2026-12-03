# Pika SMP Lobby

A large command-based floating fantasy-city lobby build for the Pika SMP **Paper 26.3** lobby server (Geyser Java + Bedrock compatible).

## Approved design

Based on the reference image supplied in chat:
- Large floating island with a layered rocky underside
- Central circular plaza with concentric decorative rings
- **Small flat Poké Ball floor mosaic** in the centre of the plaza; players spawn above it
- Fantasy castle, tall landmark towers, colourful domed halls
- Radial paths, garden islets, trees, lanterns and water details

The Poké Ball is an inlaid floor pattern, not a giant 3D ball or capsule.

## Build file

`pika-lobby-26.3.mcfunction` is the detailed build function. It builds around:
- Centre: X=0, Z=0
- Plaza floor: Y=120
- Intended player spawn: X=0, Y=122, Z=0

## Install and run

1. **Back up the Lobby world** or create a separate test world first. This build overwrites blocks in a large area around the origin.
2. Download `pika-lobby-26.3.mcfunction`.
3. Put it into a datapack folder as:
   `<world>/datapacks/pika/data/pika/function/build_lobby.mcfunction`
4. Add a `pack.mcmeta` file in the datapack root. Its `pack_format` must match the data-pack format supported by your exact Paper 26.3 build. Do not guess this number; check the server's version documentation or a compatible generated datapack.
5. Run `/reload`, then `/function pika:build_lobby` as an operator.
6. After checking the build, set the lobby spawn to **0 122 0** using your spawn-management plugin or server command.

## Important notes

- This repository contains the build function source, not a pre-generated Minecraft world save or a ready-made ZIP datapack.
- The function is a large one-shot build. Run it during maintenance on a backed-up test world and watch the console for command errors.
- It does not install NPCs, configure a proxy, or change your Survival server.
- Geyser displays the resulting vanilla blocks to Bedrock players too.
- The function has not yet been tested on your live server; inspect the test build before moving it to the production Lobby.
