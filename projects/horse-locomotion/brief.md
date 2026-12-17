---
title: Horse Locomotion
status: idea
created: 2026-12-17
updated: 2026-12-17
owner: ituzaingostudio
repo: ituzaingostudio/horse-locomotion
tags: [library, game-dev, horse, animation]
stack: [c]
effort:
priority:
---

# Horse Locomotion

## Summary *

Not a game: a reusable, plug-and-play library that gives any game a horse that moves with
pure realism, think the horses of Red Dead Redemption 2. The aim is to reach real-life
movement and animation, maximising realism for whoever wants a realistic horse mechanic in
their game. It still aims to be lightweight (low RAM use), but less strictly than Caballus.

## Problem *

A game that wants a realistic horse has to build its locomotion and animation from scratch
(or have an RDR2-sized budget). The user wants that work done once, as reusable code that
other games can drop in.

## Users and context

- Game developers who want a realistic horse in their game, in any engine.
- The user's own games, e.g. [Caballus](../caballus/brief.md), which stays the arcade,
  relaxing horse game; this project is its realistic, reusable counterpart.

## Success criteria *

- [ ] 

## Scope *

### Must (MVP)

- Body and movement: gaits, transitions between them, turning, slopes, foot placement on
  the terrain, momentum, idles.

- Riderless: the horse alone.

### Later

- A rider: rider input, mounting, rider posture following the horse.
- Behaviour: a horse "mind" (spooking, temperament, herd following).

### Not doing

- Not a game itself.

## Constraints

- Development costs $0 (workspace rule).
- Lightweight, low RAM use, but more flexible than Caballus's limits.
- Original work: nothing taken from RDR2 or other games (assets, animation data, code);
  RDR2 is only the bar for realism.

## Decided

- Name: Horse Locomotion, repo `horse-locomotion`.
- Form: an engine-agnostic core library with no engine dependency, plus thin adapters for
  engines (e.g. Godot, Unity, Unreal, Caballus's own engine).
- First version covers body and movement; behaviour comes later.
- Open source under the MIT licence, public repo `ituzaingostudio/horse-locomotion`.
- Core written in C.
- Riderless first; rider support later.
- Usage policy: allowed. A game-development library about horse movement; nothing in
  Anthropic's Usage Policy applies.

## Open questions *

- [x] Name? → horse-locomotion.
- [x] Form? → Engine-agnostic core plus engine adapters.
- [x] How far does realism reach first? → Body and movement; behaviour later.
- [x] Licence? → Open source, MIT.
- [x] Rider in the first version? → No, riderless first.
- [x] Core language? → C.
- [x] Repo owner? → ituzaingostudio.
- [ ] How is realistic motion produced? → The user asked for thorough research first
  (mocap and motion matching, physics and biomechanics, learned controllers); if it is
  unsatisfying, physics + biomechanics. Options:
  - physics + biomechanics: simulated skeleton driven by published gait data;
  - motion matching on horse mocap: closest to RDR2, needs a permissive dataset.

## Risks and unknowns

- RDR2's horses come from extensive motion capture of real horses and a large team;
  matching that alone, at $0, is the core risk.

## First session

- 

## References

- [Caballus brief](../caballus/brief.md): the arcade sibling; its research on horse motion
  data (PFERD, Vienna Horse Data Collection) and gait checks applies here too.

## Log

- 2026-12-17: created, from the Caballus idea, aimed at pure realism as a reusable library.
- 2026-12-17: round 1: name, engine-agnostic core, body and movement first, MIT.
- 2026-12-17: round 2: riderless first, C, ituzaingostudio; motion approach pending research.
