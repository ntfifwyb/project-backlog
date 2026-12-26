# project-backlog

Projects I haven't started yet, one brief each. A brief is a spec written so that
starting the project later takes one sentence: "start <name> from the backlog".

## How it works

1. **Capture**: `/new-idea` (or `backlog new <name>`) creates `projects/<name>/brief.md`
   from the template. Status `idea`: rough is fine.
2. **Refine**: fill in the brief until `backlog check` accepts it as `ready` (success
   criteria, an MVP, every open question answered).
3. **Start**: `/start-project <name>` creates the repo, copies the brief in as its spec,
   records the decisions, writes the first handoff, and removes the brief from here.
4. **Archive**: ideas I drop stay here as `archived`, with the reason in their Log.
5. **Triage**: `/triage-backlog` now and then: stale ideas, gaps, overlaps, what to start next.

Statuses: `idea` → `ready`, or `archived` from either. A started project leaves the
backlog; only `started/<name>.md` (a few lines: repo, dates, summary) stays, as history.

## Layout

```
projects/<name>/
  brief.md   the spec (frontmatter + sections; see _template/brief.md)
  refs/      material the project needs: links, PDFs, screenshots, sample data
  notes.md   loose thinking, not instructions (optional)
started/<name>.md   what a started project leaves behind: repo, dates, one-line summary
_template/   brief.md (the template) and EXAMPLE.md (a finished brief)
```

`<name>` is the future repo name: lowercase, kebab-case, the full name, no abbreviations.

## Index

Rebuilt by `backlog index`; don't edit by hand.

<!-- backlog:index:start -->
### Ready (6)

| Project | Summary | Tags | Pri | Effort | Updated |
|---|---|---|---|---|---|
| [antclny](projects/antclny/brief.md) | An ant colony simulation that runs as a webpage, made to be watched. | simulation, web |  |  | 2026-11-11 |
| [caballus](projects/caballus/brief.md) | A videogame about horses where you are a horse; you don't ride one. | game, 3d, horse |  |  | 2026-12-17 |
| [file-converter](projects/file-converter/brief.md) | A general file converter (an ffmpeg wrapper "or whatever" does the job) that converts files to other formats,… | converter, ffmpeg, downloader, desktop, web |  |  | 2026-11-11 |
| [good-or-bad](projects/good-or-bad/brief.md) | A "classifier" where the human is the classifier, made as an Anki deck. | education, health, habits |  |  | 2026-11-12 |
| [real-world-ores](projects/real-world-ores/brief.md) | A Minecraft mod whose goal is to add every ore from real life: every listed mineral (the IMA list, roughly 6,… | minecraft, mod, game |  |  | 2026-11-19 |
| [stopwatch](projects/stopwatch/brief.md) | An extremely minimalistic stopwatch app: a small, monochrome window with no window bar, draggable from anywhe… | desktop, utility |  |  | 2026-11-12 |

### Idea (2)

| Project | Summary | Tags | Pri | Effort | Updated |
|---|---|---|---|---|---|
| [felis-catus](projects/felis-catus/brief.md) | A Minecraft mod: "think Better Dogs Next, but cats". | minecraft, mod, game, cats |  |  | 2026-12-26 |
| [vehicle-telemetry-decoder](projects/vehicle-telemetry-decoder/brief.md) | A tool the user will actually use on their own car: a device plugged into the car sends its raw data to an ap… | automotive, obd-ii, mobile |  |  | 2026-11-11 |

### Started (16)

| Project | Repo | Summary | Started |
|---|---|---|---|
| [development-statistics](started/development-statistics.md) | [verticillum/development-statistics](https://github.com/verticillum/development-statistics) | A terminal command, in the style of `autopilot` in claude-toolkit, that shows a comprehensive list of the user's stats on Claude, GitHub, or development in general: cost usage (even on a subscription, where there is no bill), tokens, and so on. | 2026-11-26 |
| [diplomatic-vat-refund](started/diplomatic-vat-refund.md) | [ntfifwyb/diplomatic-vat-refund](https://github.com/ntfifwyb/diplomatic-vat-refund) | Automate as much as possible of the VAT reimbursement process for diplomatic entities in Germany (missions and their members, who reclaim VAT from the Bundeszentralamt für Steuern, BZSt). | 2026-11-05 |
| [goose](started/goose.md) | [prsnlmc/goose](https://github.com/prsnlmc/goose) | Goose is the owner's Forge 1.20.1 Minecraft modpack (about 220 mods: Create, Mekanism, AE2, Ad Astra, Ice and Fire, MineColonies and more), played co-op with their partner. | 2026-12-20 |
| [higher-dimensions](started/higher-dimensions.md) | [instructional-pages/higher-dimensions](https://github.com/instructional-pages/higher-dimensions) | A public, browser-based course for properly learning how dimensions work: 4D first, then 5D, 6D and beyond. | 2026-10-27 |
| [horse-locomotion](started/horse-locomotion.md) | [ituzaingostudio/horse-locomotion](https://github.com/ituzaingostudio/horse-locomotion) | Not a game: a reusable, plug-and-play library that gives any game a horse that moves with pure realism, think the horses of Red Dead Redemption 2. | 2026-12-17 |
| [inpdcmprssr](started/inpdcmprssr.md) | [cmprssd/inpdcmprssr](https://github.com/cmprssd/inpdcmprssr) | A tool that extracts a compressed file and deletes the parts of it it has already read as it goes, so extracting doesn't need disk space for both the archive and its output. | 2026-11-26 |
| [lix](started/lix.md) | [ntfifwyb/lix](https://github.com/ntfifwyb/lix) | Linux on the user's own iPhone X, so the phone becomes their communication device with their devbox (a ThinkCentre running Arch Linux): pick it up, connect remotely over SSH, work. | 2026-12-11 |
| [mathematics](started/mathematics.md) | [prsnlanki/mathematics](https://github.com/prsnlanki/mathematics) | A mathematics Anki deck, `Mathematics` in Anki, built like the user's other prsnlanki decks (deutsch, english, espanol, esperanto): one repo, one subdeck folder per kind of card, packaged into one `.apkg`. | 2026-11-19 |
| [nfsh](started/nfsh.md) | [cmprssd/nfsh](https://github.com/cmprssd/nfsh) | nfsh is a heavily optimized version of **Need for Speed: Heat** (Ghost Games / EA, 2019), in the same spirit as `cmprssd/swjkja`: the same game, but a smaller footprint on disk, much faster, and more reliable. | 2026-10-30 |
| [ntfifwyb](started/ntfifwyb.md) | [ntfifwyb/ntfifwyb](https://github.com/ntfifwyb/ntfifwyb) | A minimalist portfolio shown on the user's GitHub profile page (https://github.com/ntfifwyb), built as a GitHub profile README. | 2026-11-25 |
| [panthera-tigris](started/panthera-tigris.md) | [instructional-pages/panthera-tigris](https://github.com/instructional-pages/panthera-tigris) | A multi-lesson, in-depth browser course about the tiger (*Panthera tigris*): "everything possible known about a tiger". | 2026-11-26 |
| [portfolio-website](started/portfolio-website.md) | [ntfifwyb/portfolio-website](https://github.com/ntfifwyb/portfolio-website) | The user's personal portfolio as a standalone website on their own domain, the link that goes on their CV "and whatnot". | 2026-11-28 |
| [quantum-zeno-effect](started/quantum-zeno-effect.md) | [instructional-pages/quantum-zeno-effect](https://github.com/instructional-pages/quantum-zeno-effect) | A GitHub Pages site where you learn about the quantum Zeno effect. | 2026-10-30 |
| [steam-free-license-remover](started/steam-free-license-remover.md) | [verticillum/steam-free-license-remover](https://github.com/verticillum/steam-free-license-remover) | A headless Linux recreation of the user's browser-console script (`refs/browser-console-version.js`) that bulk-removes free licenses from their own Steam account. | 2026-12-12 |
| [van-buren-van-buren-and-van-buren](started/van-buren-van-buren-and-van-buren.md) | [permylastemailstudios/van-buren-van-buren-and-van-buren](https://github.com/permylastemailstudios/van-buren-van-buren-and-van-buren) | A Garry's Mod gamemode for office roleplay. | 2026-11-20 |
| [voice-home-control](started/voice-home-control.md) | [ntfifwyb/voice-home-control](https://github.com/ntfifwyb/voice-home-control) | A home control assistant with voice control, for the user's own home: a standalone app that listens for fixed spoken commands, recognised offline, and controls their Xiaomi Smart LED Bulb and Xiaomi Smart Tower Fan 2 over Xiaomi's local MIoT protocol. | 2026-11-14 |

### Archived (1)

| Project | Summary | Tags | Pri | Effort | Updated |
|---|---|---|---|---|---|
| [daily-digest](projects/daily-digest/brief.md) | A daily digest, "sort of a morning message", for the user's main computer (a ThinkPad T15). | desktop, personal |  |  | 2026-12-11 |
<!-- backlog:index:end -->
