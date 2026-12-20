---
title: Goose
status: ready
created: 2026-12-20
updated: 2026-12-20
owner: prsnlmc
repo:
tags: [minecraft, modpack, game]
stack: [prism-launcher, forge, packwiz-format]
effort: L
priority: 1
---

# Goose

## Summary *

Goose is the owner's Forge 1.20.1 Minecraft modpack (about 220 mods: Create, Mekanism, AE2,
Ad Astra, Ice and Fire, MineColonies and more), played co-op with their partner. This repo
makes the pack reproducible and maintainable: the Prism Launcher instance's mod list,
configs, quests, datapacks and play setup live in git, so every change is reviewed, both
players' copies stay identical, and a broken change can be rolled back.

## Problem *

The pack lives only in the owner's Prism instance folder and is shared by exporting a
900 MB zip. Changes made ad hoc (configs, a datapack, a timeout setting) were not
versioned or tested: a mining-dimension datapack crashed the partner's world, and the two
copies drift (a mod added on one side blocks joining). Connection problems took hours to
diagnose because nothing about the setup was written down.

## Users and context

- The owner (Linux, ThinkPad T15, Iris Xe, 15 GB RAM: tuned for FPS) and their partner
  (Windows 10, RTX 4090, 64 GB RAM), playing together several times a week.
- The partner hosts the world on her PC (Open to LAN); the owner joins over Tailscale
  (both machines are on the owner's tailnet; the link is direct, not relayed).
- Prism Launcher on both sides (Flatpak on the owner's machine). Instance name `goose`.

## Success criteria *

- [ ] When someone clones the repo and follows the README, they get a Prism instance with
      exactly the pack's mods (by `.pw.toml` metadata, downloaded by Prism/packwiz, never
      jars in git) and configs.
- [ ] When the owner changes the pack, a script shows what differs between the repo and the
      live instance, and another applies the repo to the instance.
- [ ] When the partner's copy must be updated, there is one documented, short path for her
      (no 900 MB zip per change).
- [ ] When a worldgen change (datapack, ore, dimension) is made, a local check runs a
      headless Forge server with the pack and generates chunks in the affected dimensions;
      it fails on a crash such as "Feature order cycle found".
- [ ] `docs/PLAYING.md` describes how to host and join over Tailscale, the first-world
      checklist, and the known fixes (Packet Fixer `timeout=20`), so no step lives only in a
      chat.

## Scope *

### Must (MVP)

- Import the current `goose` instance: `mods/.index/*.pw.toml`, `config/`, `defaultconfigs/`,
  `new-world-datapacks/`, FTB Quests generator, icon, instance settings worth keeping.
- Scripts: diff repo vs instance, apply repo to instance, build the share export.
- Headless worldgen smoke test (local-ci), including the mining dimension.
- `docs/PLAYING.md`: Tailscale hosting and joining, first-world checklist, known fixes.

### Later

- Mining-dimension ores datapack, rebuilt and tested (the earlier one crashed a world;
  never re-add `fossil:*` features: Fossils already injects them into every biome).
- Solar Flux panels missing from JEI's list (they exist; recipes work via U on parts).
- Join time: JEI takes 35–45 s on every join.
- A dedicated server on the partner's PC, if Open to LAN keeps timing out.

### Not doing

- Hosting on the owner's ThinkCentre (i5-7400T, 4 cores, 7.7 GB RAM, runs autopilot): too
  small for a 220-mod server next to autopilot.
- Paid hosting or paid services.
- Committing mod jars or world saves.
- Loose jars: every mod is Prism-managed with a `.pw.toml` in `mods/.index`.

## Constraints

- Development costs $0: no GitHub Actions; checks run with local-ci.
- Mods only through Prism (`.pw.toml` metadata), never loose jars.
- The partner's side must stay simple: she is not technical; changes that need her action
  come with short, explicit steps.
- Laptop-only FPS settings (`options.txt` video settings, embeddium, oculus) are never sent
  to the partner.

## Decided

- Name `goose`, owner GitHub org `prsnlmc` (Minecraft-only org), private repo.
- Play over Tailscale; the partner hosts with Open to LAN (World Host's "Open to Friends"
  replaces that button and also opens the LAN port). World Host stays installed as backup.
- Packet Fixer `timeout=20` on both sides (higher values stretch the server keepalive and
  caused "Timed out" kicks during the client's JEI freeze on join).
- Hosting on the ThinkCentre was ruled out (see Not doing).

## Open questions *

- [x] Who hosts? → The partner's PC, Open to LAN, over Tailscale; ThinkCentre too small.
- [x] Repo visibility? → Private.

## Risks and unknowns

- Prism instance files are rewritten by Prism while it runs (`instance.cfg`): apply scripts
  must run with Prism closed or skip those files.
- A headless server needs client-only mods removed (oculus, embeddium, world-host,
  shoulder surfing and others); keep that list in the repo.
- Timeouts when the host teleports to ungenerated terrain; pregeneration (Chunky) helps.

## First session

- Create the repo layout, import the instance's tracked files, write the diff and apply
  scripts and `docs/PLAYING.md`, and set up local-ci with the headless worldgen test.

## References

- Live instance: `~/.var/app/org.prismlauncher.PrismLauncher/data/PrismLauncher/instances/goose/minecraft`.
- Memory notes: `minecraft-modpack-next`, `minecraft-new-world-checklist`.

## Log

- 2026-12-20: created from the goose co-op sessions; set ready. Success criteria, scope and First session drafted by Claude from those sessions, pending the owner's review.
