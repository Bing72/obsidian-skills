---
name: obsidian-markdown
description: Create or edit Obsidian notes when wikilinks, embeds, callouts, properties, or other Obsidian-specific Markdown syntax is required.
---

# Obsidian Markdown

Use valid Obsidian-specific Markdown for the requested note. Ordinary Markdown documents that do not need Obsidian syntax are outside this skill.

## Safety and scope

- For read-only inspection, use the current local files as a snapshot and say that no sync was performed.
- Read and modify only the requested note plus directly relevant linked notes or indexes. Do not perform an opening sync or traverse the whole wiki.
- Sync only when the user explicitly requests it and the approved scope permits that external mutation.
- In `<VAULT>`, preserve established Korean paths, wikilinks, frontmatter, and source notes. Treat `원본 문서/` as raw source material; put interpretation in a separate synthesis or decision note rather than rewriting the source.
- Preserve existing `semantic_role` classification and folder structure unless the user explicitly requests a compatible change.
- Never store secrets, tokens, OAuth/session data, raw logs, or private credentials in the vault.

## Required invariants

- Preserve unrelated content and existing link targets.
- Use `[[wikilinks]]` for vault-internal notes, or Markdown links if the vault is set to use them (see [VAULT_SETTINGS.md](references/VAULT_SETTINGS.md)), and normal Markdown links for external URLs.
- Keep YAML frontmatter valid and verify edited links, embeds, callouts, and block references. Claim reading-view rendering only when it was actually checked in Obsidian.

## Read when needed

- For wikilinks, tags, comments, highlighting, math, Mermaid, footnotes, and a complete example, read [SYNTAX_REFERENCE.md](references/SYNTAX_REFERENCE.md).
- When writing files directly, read [VAULT_SETTINGS.md](references/VAULT_SETTINGS.md) for the vault's link format, attachment folder, new-note location, templates and daily-notes settings.
- For detailed syntax, read only the relevant reference: [PROPERTIES.md](references/PROPERTIES.md), [EMBEDS.md](references/EMBEDS.md), or [CALLOUTS.md](references/CALLOUTS.md).
