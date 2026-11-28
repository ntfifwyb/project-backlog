---
title: Portfolio Website
status: idea
created: 2026-11-28
updated: 2026-11-28
owner: ntfifwyb
repo:
tags: [portfolio, website]
stack: []
effort:
priority:
---

# Portfolio Website

## Summary *

The user's personal portfolio as a standalone website on their own domain, the link that
goes on their CV "and whatnot".

## Problem *

The only portfolio today is the GitHub profile README
([ntfifwyb/ntfifwyb](https://github.com/ntfifwyb/ntfifwyb)), which lives on GitHub's profile
page. That's "just for GitHub's profile": there's no site of their own, on their own domain,
to put on a CV.

## Users and context

- People who see the user's CV (and other places the link is shared).

## Success criteria *

- [ ] When someone opens the user's domain, the site loads over HTTPS, and that link is on
      the user's CV.

## Scope *

### Must (MVP)

- A website served on the user's own domain.
- Sections the user listed: projects, skills, contact, hobbies, blog, "..." (list not final).
- Projects shown in a creative way, using two concepts the user picked: a tesseract (groups
  are the cells of a rotating 4D hypercube) and a decompressor (text starts squashed and
  decompresses as you scroll or hover).

### Later

- 

### Not doing

- Replacing the GitHub profile README: that stays a separate project.

## Constraints

- Development costs $0 (workspace rule); paying for a domain or hosting is the user's decision.

## Decided

- Separate from the GitHub profile README project (`ntfifwyb/ntfifwyb`).
- MVP success = live on the domain and linked from the CV.
- Creative concept: tesseract + decompressor (concepts 5 and 6 below).

## Open questions *

- [x] Main job of the site? → Projects, skills, contact, hobbies, blog, "..." (more than a
      project showcase).
- [x] Success criterion? → Live on the domain and linked from the CV.
- [x] Creative concept for showing projects (a globe was the starting thought)? →
      5 and 6: tesseract + decompressor (user, 2026-11-28). How they combine is open. Options
      Claude suggested on 2026-11-28, from the user's repos and workflow:
      1. Two-hemisphere globe: the profile README's split made 3D (Development / Research
         hemispheres, AI as the core); groups are regions, projects are cities; empty
         areas stay unmapped until a project lands there.
      2. Ant colony: projects are chambers in a live nest; ants (the sessions) carry work
         between them; the nest grows as projects start (ties to antclny).
      3. The factory: the site is the idea → brief → repo → shipped pipeline itself, fed
         by real backlog/devstats numbers; at night it shows the autopilot queue running.
      4. Mineral cabinet: each project is a specimen with a museum label (Latin names,
         dates, "found in"), drawers per group (ties to real-world-ores).
      5. Tesseract: groups are the cells of a 4D hypercube you rotate to bring forward
         (ties to higher-dimensions).
      6. Decompressor: everything starts squashed (cmprssd, ntfifwyb) and decompresses
         as you scroll or hover; the whole site fits in a few KB.
      7. Living spider web: the README's web made physical; strands tremble on hover, new
         projects get spun in.
      → 2026-11-28: user is "with 1, 3, 5, 6, and 7" (2 and 4 dropped); still choosing.
        Claude's combined suggestion: the globe is the world; web strands are the arcs
        between related projects; the factory is the globe's night side (lit cities =
        sessions running, day/night line in the user's real time); decompressor is the
        loading and text layer; the tesseract is the Research mode.
- [ ] Which domain? → Not yet; decide later (buying it is the user's decision).

## Risks and unknowns

- 

## First session

- 

## References

- [ntfifwyb/ntfifwyb](https://github.com/ntfifwyb/ntfifwyb): the existing GitHub profile README portfolio; its `docs/BRIEF.md` may hold content and style choices worth reusing.

## Log

- 2026-11-28: created. Anthropic rules check: allowed (a personal portfolio site raises nothing under the Usage Policy or Consumer Terms).
- 2026-11-28: round 1 answers (sections, creative project view, live + linked, domain later).
- 2026-11-28: concept options added (user asked for creative alternatives).
- 2026-11-28: user narrowed concepts to 1, 3, 5, 6, 7.
- 2026-11-28: concept chosen: tesseract + decompressor.
