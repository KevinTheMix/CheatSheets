---
name: add-entry
description: Add one entry (concept, tool, task, guideline) to the relevant cheat sheet of this repo, eg "add an entry for Docker@2 if it's a standard concept". Use whenever the user names a topic to file away without giving a URL.
argument-hint: <topic> [condition]
---

# Add one entry to a cheat sheet

Follow the conventions in *AGENTS.md* (always read it first), they own formatting & entry placement (see *Placing entries*).

## Workflow

1. Identify what the topic is, using official docs (Context7 first for tools/libraries, then web). Never rely on memory alone, drop/flag anything unverified
2. Honor any condition in the request (eg "if it's a standard concept"): if not met, do not add & explain why
3. Find the target sheet, section & position per *AGENTS.md*
   * Concept/tool/task/component = `## Glossary`
   * Guideline/convention/resource = `## Quick Tips` (with URL from official source)
   * Spell out acronyms from source, use official casing
4. Insert one terse one-liner, matching neighbors, with no sub-bullets unless the user asks for detail or the topic is central to the sheet
5. Re-check edited lines per *AGENTS.md*

## Rules

* Never commit
* Finish with one line: topic -> sheet/section (or skipped/pending question)
