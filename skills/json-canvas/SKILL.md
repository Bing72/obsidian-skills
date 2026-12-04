---
name: json-canvas
description: Create or edit Obsidian JSON Canvas (.canvas) nodes and edges when the requested artifact is a .canvas file.
---

# JSON Canvas

Create or modify the requested `.canvas` file while preserving unrelated nodes, edges, linked notes, and existing valid IDs.

## Safety and scope

- For read-only inspection, use the current local files as a snapshot and say that no sync was performed.
- Read only the canvas and directly relevant linked notes or indexes. Do not perform an opening sync or traverse the whole wiki.
- Sync only when the user explicitly requests it and the approved scope permits that external mutation.
- In `<VAULT>`, preserve established Korean paths, wikilinks, frontmatter classifications, and source notes; point canvas nodes at existing notes instead of moving files to fit the diagram.
- Never put secrets, tokens, OAuth/session data, raw logs, or private credentials in canvas text or linked files.

## Required invariants

- Node and edge `id` values must be unique strings. A 16-character lowercase hex ID is a generation convention, not a schema requirement; never rewrite an existing valid ID merely because its format differs.
- Every `fromNode` and `toNode` must reference an existing node.
- Preserve valid JSON and required fields for each node type; validate after every edit.

## Read when needed

- For node/edge schemas, layout, colors, workflows, and validation details, read [FORMAT_REFERENCE.md](references/FORMAT_REFERENCE.md).
- For complete canvas examples, read [EXAMPLES.md](references/EXAMPLES.md) only when a substantial example is useful.
