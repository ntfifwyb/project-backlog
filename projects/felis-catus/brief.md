---
title: Felis Catus
status: ready
created: 2026-12-26
updated: 2026-12-27
owner: ntfifwyb
repo:
tags: [minecraft, mod, game, cats]
stack: []
effort:
priority:
---

# Felis Catus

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

- [ ] When any one breed's files are deleted from the finished jar, the game still starts and
  the other breeds still spawn.
- [ ] In a new world, every breed spawns naturally in its listed biomes, shown by an
  automated spawn test.
- [ ] 100 of the mod's cats cost no more server time per tick than 100 Minecraft cats, within
  the spread of repeated runs.

## Scope *

### Must (MVP)

- 10 real cat breeds that look right: Sphynx, Maine Coon, Persian, Siamese, Munchkin, Bengal,
  Scottish Fold, Norwegian Forest, British Shorthair, Devon Rex. Each breed is its own creature that spawns in the world,
  to be found and tamed directly.
- A few original models, one per body type (slim, stocky, long-haired, short-legged...), with
  size, ears, tail and coat set per breed. A new breed needs no Java.
- Each breed spawns in biomes that fit its origin or coat.
- Two breeds can have kittens: each is randomly one parent's breed, with a coat from either.
- Behaviour like Minecraft's cat: tamed with fish, sits, follows, scares creepers and
  phantoms, brings gifts.
- What happens to Minecraft's own cats is an option on the website's configuration page: keep
  them (the default), or have the mod's breeds take the place of newly spawning ones.
- 3 to 5 real coats per breed, mostly made by recolouring shared patterns.
- Art close to Minecraft: blocky models and pixel textures at its own level of detail, with
  shapes that show the breed.
- The jar-building website, built after the 10 breeds work in a full jar; it completes the
  first release.

- On the website, per breed: coats included, spawn rate, biomes and health.
- Cat sounds from real recordings.
- A progress page like nfsh's.

### Later

- More breeds.
- An in-game book with each breed's origin and info, so the player learns a thing or two. Its
  facts come from the research.
- Training and talents, cat-like: built on what cats do (hunting, stealth, climbing, night
  sight, scaring creepers, bringing gifts), not a copy of the dog talents.

### Not doing

- Mixed-breed kittens that combine both parents' traits.
- A separately sculpted model for every breed.
- Publishing on CurseForge or Modrinth.

## Constraints

- Development costs $0 (workspace rule).
- Follows the `minecraft-mod` skill in claude-toolkit.
- Anthropic policy verdict (2026-12-26): **allowed, with limits**. The idea is free to use;
  other people's code and art are not. Original code, models, textures and sounds only.
- Better Dogs is all rights reserved. Doggy Talents Next is only partly LGPL: its own
  talents, skin system, models and textures are copyrighted. Copy nothing from either.
- No sounds taken from YouTube videos: they are other people's recordings, and copying them
  without permission is outside Anthropic's Usage Policy (third-party IP). Use recordings that
  are freely licensed, made by the owner, or used with the creator's permission, and record
  each one's source and licence.

## Decided

- Name: Felis Catus. Repo: `prsnlmc/felis-catus`, public.
- Research comes first, and is extensive.
- Personal project; the mod's own website is the only download.
- Custom jar built in the browser: pick content, tune numbers, choose among tested
  behaviour types.
- NeoForge 1.21.1 first. It won't run in the owner's goose pack (Forge 1.20.1).
- No shared framework until a second mod needs it.

## Open questions *

- [x] Name? → Felis Catus (`felis-catus`).
- [x] What is in the first version? → Breeds only; training comes later.
- [x] How do cats relate to Minecraft's own cat? → Each breed is its own creature in the world.
- [x] What should talents feel like? → Cat-like, not a mirror of the dog talents.
- [x] Version and loader? → NeoForge 1.21.1.
- [x] How many breeds first? → About 10.
- [x] How different are the models? → Shared body types with settings per breed.
- [x] Where do breeds spawn? → In matching biomes.
- [x] Kittens of two breeds? → One parent's breed, at random.
- [x] Which breeds first? → The 10 listed under Must, chosen for the widest variety.
- [x] What happens to Minecraft's own cats? → An option on the website; keeping them is the default.
- [x] Behaviour before talents? → Like Minecraft's cat.
- [x] Art style? → Close to Minecraft.
- [x] Coats per breed? → 3 to 5.
- [x] When does the website come? → After the mod works, within the first release.
- [x] What can the website change? → Coats, spawn rate, biomes and health per breed.
- [x] Sounds? → Real recordings; not from YouTube without permission (see Constraints).
- [x] Repo? → prsnlmc, public, with a progress page like nfsh's.
- [x] Is the research list (refs/research-list.md) complete? → Yes, as written.

## Risks and unknowns

- Real breeds need original models and textures, probably the largest part of the work.

## First session

- The research, by `refs/research-list.md`: a sourced profile of each breed, plus the
  sections on all cats and on the mod.

## References

- `refs/research-list.md`: what the first task researches.
- [nfsh](https://github.com/cmprssd/nfsh): model for the progress page
  (`scripts/progress_page.py`, `scripts/publish-progress.sh`; published on Cloudflare).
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
- 2026-12-26: round 2: breed count, models, spawning, kittens.
- 2026-12-26: round 3: the 10 breeds, Minecraft's own cats, behaviour, success criteria.
- 2026-12-26: round 4: default for Minecraft's cats, art style, coats, website timing.
- 2026-12-26: round 5: renamed from Better Cats, website settings, sounds, repo, progress page;
  extensive research becomes the first task.
- 2026-12-27: research list approved; in-game breed book added under Later.
- 2026-12-27: idea → ready
