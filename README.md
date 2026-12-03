# Pika SMP Lobby — Minecraft Java 26.3

A command-based datapack build for the Pika SMP floating fantasy island lobby. Intended for your Paper 26.3 + Geyser Lobby server.

## Approved design
- Large floating island with layered rocky underside
- Central circular plaza with concentric decorative rings
- Small, flat Poké Ball floor mosaic in the plaza centre; intended spawn is above it
- Fantasy castle, tall landmark towers, colourful domed halls
- Radial paths, garden islets, trees, lanterns and water details

The Poké Ball is an inlaid floor pattern, **not** a giant 3D ball or capsule.

## Datapack files
- `pack.mcmeta` — Java 26.3 data pack format 121.0
- `data/pika/function/build_lobby.mcfunction` — runtime function at `pika:build_lobby`
- `pika-lobby-26.3.mcfunction` — readable source copy

## Install
1. Back up the Lobby world or create a fresh test world. The build overwrites blocks around X=0, Z=0 across a large area.
2. Download the repository as ZIP and extract it. The extracted folder containing `pack.mcmeta` is the datapack root.
3. Copy that folder into `<Lobby-world>/datapacks/`.
4. Start/reload the server and run `/datapack list` to verify the pack is enabled. If needed run `/reload`.
5. As an operator, run `/function pika:build_lobby` in the test world.
6. Inspect the result and console before using it in the production Lobby.
7. After verifying the centre, set the lobby spawn to `0 122 0` using your spawn plugin or server command.

## Important
- This is a datapack build function, **not a pre-generated Minecraft world save**.
- It has not been executed/tested on your live server. Always test on a backup or fresh world first.
- It is a large one-shot function; run during maintenance and watch the console for errors/performance impact.
- It does not install NPCs, configure your proxy, or change the Survival server.
- Geyser clients see the same vanilla blocks.
