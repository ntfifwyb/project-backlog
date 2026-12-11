---
title: Daily Digest
status: archived
created: 2026-12-11
updated: 2026-12-11
owner: ntfifwyb
repo:
tags: [desktop, personal]
stack: []
effort:
priority:
---

# Daily Digest

## Summary *

A daily digest, "sort of a morning message", for the user's main computer (a ThinkPad T15).
It stays on the lock screen throughout the whole day.

## Problem *

Not stated yet.

## Users and context

- The user, on one laptop: ThinkPad T15, Arch Linux, Hyprland.
- The lock screen today is hyprlock: true black, white text, only a password field in the
  centre, fingerprint unlock. Its config is in `ntfifwyb/personal-linux-setup`
  (`hosts/thinkpadt15/home/.config/hypr/hyprlock.conf`). The user had its clock removed on 2026-11-25.
- hypridle locks after 5 minutes idle and turns the screen off at 6, so on an idle laptop the
  lock screen is visible for about a minute, then again on wake.

## Success criteria *

- [ ] 

## Scope *

### Must (MVP)

- A digest for the day, shown on the T15's lock screen all day.

### Later

### Not doing

## Constraints

- Development costs $0.
- Anyone near the laptop can read a lock screen, so whatever is on it is effectively public.

## Decided

- Where it shows: the lock screen of the ThinkPad T15, all day.
- Policy check (Anthropic Usage Policy, effective 2026-12-08, and Consumer Terms, effective
  2025-10-08, read 2026-12-11): **allowed, with limits**. A private digest of the user's own
  data is fine. If Claude writes any of it on a schedule, the Consumer Terms bar automated
  access except through an API key or where Anthropic explicitly permits it; settle which
  route is allowed before building that part.

## Open questions *

- [ ] What should it contain?
- [ ] Why build it: what should it change about the day?
- [ ] Is the text written by Claude, or plain data from scripts?
- [ ] Is it fixed in the morning, or refreshed during the day?

## Risks and unknowns

- hyprlock shows text through labels that can run a command; check early that a multi-line
  digest lays out well beside the password field.

## References

- `ntfifwyb/personal-linux-setup`: the current lock screen and idle configuration.

## Log

- 2026-12-11: created.
- 2026-12-11: archived: the user dropped the idea during the first question round; no reason given
