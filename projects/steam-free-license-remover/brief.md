---
title: Steam Free License Remover
status: idea
created: 2026-12-12
updated: 2026-12-12
owner: ntfifwyb
repo:
tags: [steam, linux, waybar, cli]
stack: []
effort:
priority:
---

# Steam Free License Remover

## Summary

A headless Linux recreation of the user's browser-console script
(`refs/browser-console-version.js`) that bulk-removes free licenses from their own Steam
account. No browser and no GUI if possible; while it runs, a waybar module shows that it is
running. It goes in "mycelium", the user's tools directory.

## Problem

Today the script must be pasted into the browser console on
store.steampowered.com/account/licenses, with a helper pop-up window that must stay open for
hours because Steam rate-limits removals (code 84). The user wants it to run in the
background on their Linux setup instead.

## Users and context

The user only, on their Arch Linux machine with waybar, against their own Steam account.

## Success criteria

- [ ] 

## Scope

### Must (MVP)

- Same behaviour as the browser version: walk all license pages, remove every license
  that has a "Remove" link (purchases and gifts have none, so they are never touched),
  optional KEEP list (name substring, regex, package id), wait and retry on rate limit,
  skip a license after 3 failed attempts, resumable because removed licenses disappear.
- Headless: no browser, no GUI.
- A waybar module that shows it is running.

### Later

- 

### Not doing

- A GUI or a browser window.

## Constraints

- Linux (Arch, waybar). Development costs $0.
- No Steam password, cookies or tokens in the repo.

## Decided

- Lives in mycelium, the user's tools directory.

## Open questions

- [ ] Where is mycelium? No `mycelium` folder under ~/organizations and no
  `ntfifwyb/mycelium` repo on GitHub exist yet.

## Risks and unknowns

- **Anthropic rules:** allowed. Automating the user's own Steam account for their own
  housekeeping is not covered by any Usage Policy restriction (no other people's accounts
  or data, no harm).
- **Third-party rules (user's decision):** Steam's Subscriber Agreement restricts automated
  access; the browser script already does this, and a headless client is the same risk in
  a different form. Removing a giveaway license can't be undone once it's no longer free.
- Logging in without a browser: Steam login (password + Steam Guard) or reusing a session
  cookie; the session expires and needs refreshing.
- Steam can change the licenses page HTML or the `removelicense` endpoint.

## First session

- 

## References

- `refs/browser-console-version.js`: the user's working browser-console script; the
  behaviour, endpoints (`/account/removelicense`, result codes 1, 29, 84, 21) and pacing to
  recreate.

## Log

- 2026-12-12: created.
