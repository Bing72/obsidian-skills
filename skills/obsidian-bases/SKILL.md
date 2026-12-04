---
name: obsidian-bases
description: Create or edit Obsidian .base files when the requested artifact needs Bases filters, formulas, summaries, or views.
---

# Obsidian Bases

Create or modify only the requested `.base` file and the minimum directly related notes needed for its fields or links.

## Safety and scope

- For read-only inspection, use the current local files as a snapshot and say that no sync was performed.
- Read only the target Base and directly relevant notes, properties, or indexes. Do not perform an opening sync or traverse the whole wiki.
- Sync only when the user explicitly requests it and the approved scope permits that external mutation.
- In `<VAULT>`, preserve established Korean paths, wikilinks, frontmatter, and source notes. Do not reorganize the vault to satisfy a view.
- Never expose secrets, tokens, OAuth/session data, raw logs, or private credentials through filters, formulas, summaries, or displayed columns.

## Required invariants

- Keep the file valid YAML and preserve unrelated views and properties when editing.
- Ensure every `formula.X` used by a view or property is defined, and quote YAML expressions safely.
- Date subtraction returns a `Duration`, not a number. Access a numeric field such as `.days` or `.hours` before numeric operations like `.round()`.
- Validate syntax locally. Claim Obsidian rendering only when it was actually opened and checked in Obsidian.

## Read when needed

- For schema, filters, properties, views, examples, quoting, and troubleshooting, read [BASES_GUIDE.md](references/BASES_GUIDE.md).
- For function signatures and Duration/date behavior, read [FUNCTIONS_REFERENCE.md](references/FUNCTIONS_REFERENCE.md).
