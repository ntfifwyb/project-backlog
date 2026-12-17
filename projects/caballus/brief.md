---
title: Caballus
status: ready
created: 2026-12-17
updated: 2026-12-17
owner: ituzaingostudio
repo: ituzaingostudio/caballus
tags: [game, 3d, horse]
stack: [c, sdl3, opengl]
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

- [ ] When running in the MVP landscape, the game uses under 256 MB of RAM.
- [ ] When galloping across the landscape at 1080p, it holds a steady 60 fps on the
  development machine (ThinkCentre M710q: i5-7400T, Intel HD 630 integrated graphics).
- [ ] When packaged for Linux, the tarball is under 100 MB.
- [ ] In each gait (walk, trot, canter, gallop), the hoof order and timing match published
  horse gait data within 10%, and the hooves don't slide on the ground.

## Scope *

### Must (MVP)

- One open landscape to run free in: open grassland, think Mongolia (steppe).
- The landscape is endless and procedural: generated as you run, never ends.
- One fixed horse: a Mongolian horse (short, stocky, thick mane).
- A day/night cycle: the sun moves through dawn, day, dusk and night. A full day lasts
  about 24 minutes. Nights are moonlit and readable: dark blue, bright stars and moon.
- Horse gaits (walk, trot, canter, gallop) that look and feel good, and a good camera.
- No goals or objectives yet, and no stamina: the horse can gallop forever.
- Controls: keyboard + mouse and gamepad from the start. Forward shifts up a gait (walk,
  trot, canter, gallop), back shifts down.
- Actions: jump over small obstacles, rear, neigh.
- Sound: no music, only nature: hooves, breathing, wind, birds.
- Life: birds (flocks rising from the grass) and distant animals as simple silhouettes.
  They react: birds take off when you gallop near; distant animals turn and move off.
- Idles when the player stops: grazing, drinking at water, head shakes, tail swishes,
  lying down.
- Weather: wind only; grass and mane move in it.
- Terrain features: rolling hills, shallow streams to splash through, rock outcrops,
  small lakes.
- Jumps are over natural obstacles only: streams, fallen logs, low rocks, ditches.
- Handling has real momentum: no turning on the spot at a gallop; wide arcs, leaning,
  slowing to turn sharply.
- A new random world each launch; the seed can be typed in to revisit a world.
- Resume where you left: on quit the game saves seed, position and time of day.
- Start: straight into the world, with a quick animation; Esc opens the menu (seed,
  settings, quit).
- Subtle camera shake at a gallop, with a setting to turn it off.
- Gamepad rumble: light pulses on hoof strikes at a gallop and on landing jumps.
- The horse can't die or get hurt: falls and deep water just stop or turn it.
- Remappable controls (keyboard and gamepad) in settings.
- Settings: resolution, vsync and three presets (low / medium / high: view distance,
  grass density, shadows).
- Mane and tail: simple physics (chains of bones swinging with speed and wind).
- Terrain changes movement: slower uphill, careful downhill, splashing and slowing in
  water, different hoof sounds per ground.
- No HUD: nothing on screen while playing, just a pause menu.

### Later

- Photo mode: freeze, fly the camera, take a screenshot.
- More breeds (e.g. a tall, elegant Arabian/Andalusian-like horse), each hand-made. The
  procedural gait adapts to each breed's proportions and speeds, so each moves differently.
- Online co-op, small sessions, not massive servers. Players can form a herd, breed with
  another player's horse (no scene for it) and have a foal.
  - 2 to 4 players per session; one player hosts, friends join (no server bills).
  - The foal is an AI horse that grows up over time.
- Rain, snow, fog and storms.
- Choice of coat colors for the horse.
- Windows port (second OS), then others.

### Not doing

- Riding a horse: the player is the horse.
- Human things in the world (fences, walls, camps) as obstacles.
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
- Engine: own engine, not Godot or another existing engine. Written in C with SDL3 and
  OpenGL 3.3 (Vulkan and pure assembly were considered and dropped).
- Camera: third person, behind and above the horse, free orbit: it stays where the
  player puts it until they move it.
- Linux first.
- Menus in English only.
- Build: plain Makefile.
- Network-ready from the MVP: fixed-step simulation and input-driven state, so co-op is an
  addition, not a rewrite.
- Horse model: built by hand, not with an AI mesh generator: Claude writes a Blender
  Python script that builds the low-poly horse from real proportions and reference photos;
  the user judges the result.
- Gaits: procedural animation driven by real horse gait data (footfall timings), with foot
  placement on the terrain; not keyframed clips.
- Textures: free CC0 photo textures (Poly Haven, ambientCG).
- Sounds: CC0 recordings (e.g. Freesound CC0).
- Asset and code licences allowed: CC0 / MIT (or equally permissive) only. No attribution
  or share-alike licences (so the Vienna Horse Data Collection is out).
- Source: closed, private repo.
- Price: free forever.
- Linux release: a single static binary plus data, in one tarball.
- Second OS: Windows, cross-compiled from Linux and tested with `win-sandbox`.
- Usage policy: allowed. An original game; nothing in Anthropic's Usage Policy applies.

## Open questions *

- [x] Name? → Caballus (alternatives considered: Equus, Ĉevalo, Pferd, Ross, Hengst).
- [x] Photorealism or PS2/PS3 look? → PS2/PS3 look with realistic textures.
- [x] Engine? → Own engine. The user asked about machine code: assembly or another
  low-level language. Tradeoffs to discuss.
- [x] MVP? → Run free in one landscape, good gaits and camera, no goals.
- [x] Language for the own engine? → C with SDL3. Assembly was dropped: one engine per
  CPU and OS, no real gain over a compiler.
- [x] Graphics API? → OpenGL 3.3.
- [x] RAM limit? → Under 256 MB.
- [x] Frame rate? → Steady 60 fps at 1080p on this machine.
- [x] Camera? → Third person.
- [x] Landscape? → Open grassland, think Mongolia.
- [x] World size? → Endless, procedural.
- [x] Horse appearance? → One fixed horse in the MVP.
- [x] Time of day? → Day/night cycle.
- [x] Input? → Keyboard + mouse and gamepad.
- [x] Speed control? → Shift up/down through gaits.
- [x] Stamina? → None.
- [x] Actions in the MVP? → Jump, rear, neigh.
- [x] Horse model? → Built by hand.
- [x] Animation? → Procedural from real gait data.
- [x] Textures? → CC0 photo textures.
- [x] Licences? → CC0 / MIT only.
- [x] Music? → None, only nature sounds.
- [x] Other life? → Birds and distant animals.
- [x] Weather? → Wind only in the MVP.
- [x] HUD? → None.
- [x] Source code? → Closed, private repo.
- [x] Price? → Free forever.
- [x] Linux packaging? → Single static binary + data.
- [x] Second OS? → Windows.
- [x] Camera control? → Free orbit.
- [x] Handling? → Real momentum.
- [x] Terrain features? → Hills, streams, rocks, lakes.
- [x] Jump obstacles? → Natural only.
- [x] World seed? → New world each launch, seed can be entered.
- [x] Saving? → Resume where you left (seed, position, time of day).
- [x] Graphics settings? → Resolution, vsync, 3 presets.
- [x] Build system? → Plain Makefile.
- [x] Mane and tail? → Simple physics.
- [x] Sounds? → CC0 recordings.
- [x] Terrain affects movement? → Yes.
- [x] Breed? → Different horses, but one in the MVP: a Mongolian horse. Other breeds later.
- [x] Do breeds move differently? → Yes, own proportions and speeds.
- [x] Herd? → Later, through online co-op: breed with another player's horse (no scene)
  and have a foal. Small sessions, not massive servers.
- [x] Co-op size? → 2 to 4 players.
- [x] Hosting? → A player hosts.
- [x] Foal? → An AI horse that grows up over time.
- [x] Network-ready engine from the start? → Yes.
- [x] Download size? → Under 100 MB.
- [x] Startup time? → No target.
- [x] Gait check? → Footfall order and timing within 10% of published data, no sliding.
- [x] First session? → Steppe + placeholder horse.
- [x] Who builds the model? → Claude, via a Blender Python script.
- [x] Languages? → English only.
- [x] Remappable controls? → Yes.
- [x] Photo mode? → Later.
- [x] Day length? → About 24 minutes.
- [x] Night? → Moonlit and readable.
- [x] Wildlife reacts? → Yes.
- [x] Idles? → Natural idles.
- [x] Start? → Straight into the world, with a quick animation.
- [x] Camera shake? → Subtle, with an off switch.
- [x] Rumble? → Yes, with hoofbeats.
- [x] Harm or death? → No.

## Risks and unknowns

- Photorealism research (2026-12-17): AI can now generate 3D meshes (TRELLIS.2, MIT;
  Hunyuan3D 2.1, restricted licence), rig quadrupeds automatically (UniRig, MIT; Meshy and
  Tripo, paid) and generate horse gaits (Autodesk MotionMaker in Maya, paid). None of it
  reaches AAA photorealism, and photoreal assets would break the lightweight goal.
- Horse animation is the hardest part: the gaits and transitions between them decide
  whether it "feels like a horse".
- Open horse motion data: PFERD (licence to check), Vienna Horse Data Collection
  (CC BY-SA 3.0, share-alike applies to derivatives).

- Endless procedural terrain needs streaming (generate and free chunks as you run) from
  day one, inside the 256 MB RAM budget.

- A foal that grows up over time needs state that persists across sessions; where it is
  stored (host's save file?) is not settled.

## First session

- An SDL3 + OpenGL 3.3 window with endless procedural steppe terrain and a box-shaped
  placeholder horse that can be steered through the gaits with the free-orbit camera.

## References

- ROAM: Wild Horse Simulator (Steam app 3208940): closest existing game, sandbox as a wild horse with a herd.
- Horse Life (Steam app 2391610): unreleased survival sim as a foal.
- PFERD horse mocap dataset: https://celiali.github.io/PFERD
- Vienna Horse Data Collection: https://horse.cs.uni-bonn.de/vhdc-home.html

## Log

- 2026-12-17: created.
- 2026-12-17: round 1: name, look, own engine, MVP.
- 2026-12-17: round 2: C + SDL3 + OpenGL 3.3, RAM and fps targets, camera.
- 2026-12-17: round 3: Mongolian steppe, endless procedural world, one horse, day/night.
- 2026-12-17: round 4: input, gait shifting, no stamina, jump/rear/neigh.
- 2026-12-17: round 5: hand-made model, procedural gaits, CC0 textures, CC0/MIT only.
- 2026-12-17: round 6: nature sound only, birds and distant animals, wind, no HUD.
- 2026-12-17: round 7: private repo, free forever, static Linux binary, Windows next.
- 2026-12-17: round 8: free-orbit camera, real momentum, terrain features, natural jumps.
- 2026-12-17: round 9: random seed, resume on launch, graphics presets, Makefile.
- 2026-12-17: round 10: mane/tail physics, CC0 sounds, terrain affects movement; breed open.
- 2026-12-17: round 11: Mongolian horse first, breeds later, online co-op with foals later.
- 2026-12-17: round 12: co-op 2-4 players, player-hosted, foal grows up, net-ready engine.
- 2026-12-17: round 13: size and gait criteria, first session.
- 2026-12-17: round 14: model via Blender Python, English only, rebinding, photo mode later.
- 2026-12-17: round 15: day length, night, wildlife reactions, idles.
- 2026-12-17: round 16: start animation, camera shake, rumble, no harm.
- 2026-12-17: idea → ready
