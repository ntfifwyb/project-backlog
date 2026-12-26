---
title: Better Cats
status: idea
created: 2026-12-26
updated: 2026-12-26
owner: ntfifwyb
repo:
tags: [minecraft, mod, game, cats]
stack: []
effort:
priority:
---

# Better Cats

## Summary *

A Minecraft mod: "think Better Dogs Next, but cats". That is, what Better Dogs together with
Doggy Talents Next does for dogs (real breeds, training, care), done for cats. Modular: the
mod's website builds a jar holding only what was picked.

## Problem *

Dogs have Doggy Talents Next (training, talents, care) with Better Dogs (41 real breeds). A
first search (2026-12-26) found no cat mod that does both; the nearest are listed under
References.

## Users and context

- The owner first, as a modpack maker.

## Success criteria *

- [ ] 

## Scope *

### Must (MVP)

- Real cat breeds that look right. Each breed is its own creature that spawns in the world,
  to be found and tamed directly.

### Later

- Training and talents, cat-like: built on what cats do (hunting, stealth, climbing, night
  sight, scaring creepers, bringing gifts), not a copy of the dog talents.

### Not doing

- Publishing on CurseForge or Modrinth.

## Constraints

- Development costs $0 (workspace rule).
- Follows the `minecraft-mod` skill in claude-toolkit.
- Anthropic policy verdict (2026-12-26): **allowed, with limits**. The idea is free to use;
  other people's code and art are not. Original code, models, textures and sounds only.
- Better Dogs is all rights reserved. Doggy Talents Next is only partly LGPL: its own
  talents, skin system, models and textures are copyrighted. Copy nothing from either.

## Decided

- Personal project; the mod's own website is the only download.
- Custom jar built in the browser: pick content, tune numbers, choose among tested
  behaviour types.
- NeoForge 1.21.1 first. It won't run in the owner's goose pack (Forge 1.20.1).
- No shared framework until a second mod needs it.

## Open questions *

- [ ] Name? "Better Cats" (`better-cats`) is a working name suggested by Claude.
- [x] What is in the first version? → Breeds only; training comes later.
- [x] How do cats relate to Minecraft's own cat? → Each breed is its own creature in the world.
- [x] What should talents feel like? → Cat-like, not a mirror of the dog talents.
- [x] Version and loader? → NeoForge 1.21.1.

## Risks and unknowns

- Real breeds need original models and textures, probably the largest part of the work.

## References

- [Doggy Talents Next](https://modrinth.com/mod/doggy-talents-next): the training and care half.
- [Better Dogs X Doggy Talents Next](https://modrinth.com/mod/JT2UVYcB): the breeds half.
- [Pet Pal Cat](https://www.curseforge.com/minecraft/mc-mods/petpalcat),
  [Cozy's Improved Cats](https://www.curseforge.com/minecraft/mc-mods/cozys-improved-cats),
  [Cat Companions+](https://www.curseforge.com/minecraft/mc-mods/cat-companions): nearest
  cat mods; seen in search results only.
- [prsnlmc/goose](https://github.com/prsnlmc/goose): the owner's pack, which has both dog mods
  and `goose-cats` (seven sphynx variants on Minecraft's cat model).

## Log

- 2026-12-26: created.
- 2026-12-26: round 1: first version, creatures, talents, version and loader.
