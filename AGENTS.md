# Cheat Sheets conventions

## File structure

* One topic per file, named in Title Case after the topic (eg `Helm.md`, `Kubernetes.md`), placed in the matching `# Category/` folder
* `# Title` header, then a short subject-less intro (eg "Package manager & template engine for Kubernetes…")
* Standard sections, in this order, only those relevant:
  * `## Quick Tips` = short practical tips, optionally followed by `### Resources` (links)
  * `## Glossary` = definitions of concepts/components/tools
  * Then either `## Environment`, `## CLI` or `## API` (or app-specific ones, eg `## Menus`, `## Shortcuts`)
* When a sub-topic grows large enough (eg Helm inside Kubernetes), move it to its own file and leave a one-line entry linking to it (`see [Helm](Helm.md)`)

## List items

* Content is mostly bullet lists using `*`, nested with 2-space indentation
* Format: `* **Element** (acronym) = definition`
  * Element in bold, acronym in parentheses right after it, then ` = `
  * Acronyms are spelled out first (eg `* **Reverse Engineer Anything** (REA) = …`), expansion taken from source, never guessed
  * Glossary/tool entries carry no URLs (only `## Quick Tips` entries may), guidelines/conventions/specs (eg Keep a Changelog) are Quick Tips, not Glossary entries
  * File names and UI items/product examples in italics (eg `*_helpers.tpl*` or `*Traefik*`, older underscore italics such as `_old_` should not be emulated)
  * CLI commands/options in backticks, with options nested under their command (eg `--debug` under `helm upgrade`)
  * Command placeholders use chevrons (eg `kubectl logs <pod>`), even if the file already uses curly braces elsewhere
* Keep alphabetical order when possible
  * Glossary entries (third-party tools may form a separate trailing block)
  * CLI/API commands & their nested options (eg `-Force` before `-Recurse`)
* Terse style: no trailing periods, `&` instead of "and", `eg`/`ie` without dots, `/` for alternatives (eg "create/manage")
* Avoid article "the" whenever possible, even if not strictly grammatical: drop it, or replace with "a"/"that" (eg "trust OS store" / "use a PEM file")
* Keep one-liner bullets ideally ≤ 180 chars, and move extra detail into nested sub-bullets
* Sheets are for quick scanning, not deep dives: favor terseness, drop anything a header/parent entry already says
* Verified info only: check claims against official docs (or tool `--help`) & drop/flag anything unverified (eg no "untested" remarks)
* One definition per concept, in the sheet where it belongs
  * Avoid cross-links between sheets, since they pad text and Ctrl+F is usually enough
    * Only link when an entry can't be understood without a term/info defined in another sheet, preferably to a specific section (eg `[Link](<File.md#header>)`) rather than a whole file
* Files get their own italic entries (`* *<file>* = …`) listed before alphabetical bold entries, stating **mandatory**/**optional** & which tool produces/consumes them
* Separate commands/options get separate entries (eg `--obfuscate` vs `--split-debug-info`), never combined
* Use official spelling/casing of names (eg *ProGuard*)
  * After removing/renaming a section, fix links pointing to it

## Placing entries

* Find target sheet with `glob`/`grep`: search bare tool name, singular/plural variants & domain, not only full phrase, to avoid duplicates
  * Entry already exists = skip & report it
* Pick sheet by what the thing *is* (eg AI-based tool goes in an AI sheet, dev guideline in an architecture sheet), not by subject matter alone
* Pick section
  * Tool/product/project/concept = `## Glossary` (third-party tools may sit in a trailing `### Tools`-like block if sheet has one)
  * Guideline/convention/useful resource = `## Quick Tips`, eg `* [Title](https://...) = ...`
  * Create `## Quick Tips` before `## Glossary` if missing
* Insert one terse entry matching neighbors, in alphabetical order
  * Tangential/minor topics = one-liner summary only, no sub-bullets (inputs, options, defaults), sheets are quick references
* No sheet fits = do not create one, ask user first (propose name & folder)
* New subsection in an existing sheet only if no existing one fits, & report it
* Ambiguous placement (several plausible sheets) = ask user, offering candidates
* Re-check edited lines: newline kept between a bullet & next one, no semicolons, header followed by one blank line

## Markdown

* Every header line is followed by one blank line before content
* Do not use semicolons in Markdown
  * Use commas, parentheses, or list sub-items instead to separate clauses or additional details
* Watch newlines when editing: `old_str`/`new_str` must keep the line break between a bullet & the next one (recurring mistake: a sub-bullet glued onto the next entry), then re-check the edited lines
* The `edit` tool may rewrite `_italic_` as `*italic*` across a whole file, so check `git diff` for unrelated changes, and never `git checkout` a file to undo them (it discards the user's uncommitted edits), fix the lines instead
