# Pika SMP Lobby

A command-based starter project for the Pika SMP floating fantasy-island lobby, targeting a Paper 26.3 lobby server with Geyser (Java + Bedrock players).

## Approved visual direction

The lobby should follow the user's reference image:
- A large floating fantasy island with a dense, detailed fantasy-city layout
- A central circular plaza with a fountain and a **small Poké Ball-style floor mosaic** integrated into the plaza
- Players spawn at the centre of that floor mosaic
- The Poké Ball is a flat/inlaid floor design, **not a giant 3D ball or capsule**
- Ornate castle towers, colourful domed buildings, bridges, gardens, waterfalls and smaller floating tree islands
- Layered rocky island underside with greenery

## Current repository status

This repository currently contains a starter build-function source, not a completed or tested Minecraft world folder. The approved visual direction above is the target design; the existing starter function does not yet implement the full detailed reference build.

## Before building

1. Back up the Lobby server world.
2. Test on a copy or a fresh temporary world first.
3. Confirm the exact Java/Paper server version; datapack metadata requirements can change between releases.
4. Install the function as a datapack function using metadata compatible with the server, then run it only in a test world.

The original starter function is centred at X=0, Z=0, with its island surface around Y=120. Verify its commands and clear the build area before use.

## Planned spawn

The intended spawn is at the centre of the circular plaza, directly above the Poké Ball floor mosaic. Final coordinates will be documented after the detailed build geometry is implemented.

## Compatibility

The project targets Paper 26.3. Geyser players should see the same built blocks. NPCs, server-selector actions and proxy configuration are separate tasks and are not installed by the current starter function.
