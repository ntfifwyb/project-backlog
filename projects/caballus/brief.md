---
title: Caballus
status: idea
created: 2026-12-17
updated: 2026-12-17
owner: ituzaingostudio
repo: ituzaingostudio/caballus
tags: [game, 3d, horse]
stack: []
effort:
priority:
---

# Caballus

## Summary *

A videogame about horses where you are a horse; you don't ride one. You run wild, and the
point is to be able to run majestically, as horses do. "It's just about feeling like a
horse." Realism is intended, at the level of PS2/PS3-era games: a simple base model with
realistic textures. Lightweight, Linux first, later any OS.

## Problem *

The user wants to feel like a horse running free. Horse games are mostly about riding one;
the few where you play as a horse (see References) are not this specific game.

## Users and context

- Desktop players. Linux first; "runs on any OS" later.
- As lightweight as possible: low RAM use, small footprint.

## Success criteria *

- [ ] (not yet set)

## Scope *

### Must (MVP)

- One open landscape to run free in.
- Horse gaits (walk, trot, canter, gallop) that look and feel good, and a good camera.
- No goals or objectives yet.

### Later

- Ports to other operating systems.

### Not doing

- Riding a horse: the player is the horse.
- Herd, survival needs (hunger, thirst) and predators are not in the MVP.

## Constraints

- Development costs $0 (workspace rule).
- As lightweight as possible: low RAM and CPU use.
- Original game: no assets, names or look taken from existing horse games.

## Decided

- Name: Caballus (Latin for horse, the root of Spanish "caballo"). Repo `ituzaingostudio/caballus`.
- Look: PS2/PS3 style: a simple base model with no complexities and realistic (photo)
  textures. Garry's Mod-like graphics are also acceptable. Full photorealism was dropped
  after research (see Risks).
- Engine: own engine, not Godot or another existing engine.
- Linux first.
- Usage policy: allowed. An original game; nothing in Anthropic's Usage Policy applies.

## Open questions *

- [x] Name? → Caballus (alternatives considered: Equus, Ĉevalo, Pferd, Ross, Hengst).
- [x] Photorealism or PS2/PS3 look? → PS2/PS3 look with realistic textures.
- [x] Engine? → Own engine. The user asked about machine code: assembly or another
  low-level language. Tradeoffs to discuss.
- [x] MVP? → Run free in one landscape, good gaits and camera, no goals.
- [ ] Language for the own engine: assembly, C, or another low-level language
  (C + raylib, C + SDL/OpenGL, Zig, Rust)?
- [ ] Success criteria (e.g. RAM ceiling, frame rate on this machine, download size).
- [ ] Where the horse model, textures and animations come from (AI-generated, open
  datasets, hand-made).

## Risks and unknowns

- Photorealism research (2026-12-17): AI can now generate 3D meshes (TRELLIS.2, MIT;
  Hunyuan3D 2.1, restricted licence), rig quadrupeds automatically (UniRig, MIT; Meshy and
  Tripo, paid) and generate horse gaits (Autodesk MotionMaker in Maya, paid). None of it
  reaches AAA photorealism, and photoreal assets would break the lightweight goal.
- Horse animation is the hardest part: the gaits and transitions between them decide
  whether it "feels like a horse".
- Open horse motion data: PFERD (licence to check), Vienna Horse Data Collection
  (CC BY-SA 3.0, share-alike applies to derivatives).

## First session

- 

## References

- ROAM: Wild Horse Simulator (Steam app 3208940): closest existing game, sandbox as a wild horse with a herd.
- Horse Life (Steam app 2391610): unreleased survival sim as a foal.
- PFERD horse mocap dataset: https://celiali.github.io/PFERD
- Vienna Horse Data Collection: https://horse.cs.uni-bonn.de/vhdc-home.html

## Log

- 2026-12-17: created.
- 2026-12-17: round 1: name, look, own engine, MVP.
