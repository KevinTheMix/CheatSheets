---
name: add-bookmarks
description: Turn a pasted list of URLs/bookmarks into entries in the relevant cheat sheets of this repo. Use whenever the user drops one or more links to file away.
argument-hint: <list of URLs>
---

# Add bookmarks to cheat sheets

Follow the conventions in *AGENTS.md* (always read it first), they own formatting & entry placement (see *Placing entries*).

## Workflow

1. For each URL, fetch the page (or repo README) to learn what it is. Never guess from the URL alone, drop/flag anything unverified
2. Find the target sheet, section & position per *AGENTS.md*, skipping links already present
3. Insert one terse entry per link (URL only in `## Quick Tips` entries)
4. Re-check edited lines per *AGENTS.md*

## Rules

* Never commit
* Finish with a short table or list: URL -> sheet/section (or skipped/pending question)
