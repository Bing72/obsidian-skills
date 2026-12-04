---
name: obsidian-cli
description: Control commands, plugins, or UI state in a running Obsidian app through the Obsidian CLI.
---

# Obsidian CLI

Use the `obsidian` CLI only for work that requires a running Obsidian app.
Before app operations, verify both that `obsidian` is on `PATH` and that the
app-backed command is available. `ob sync` and `obsidian` are different tools;
the presence of one does not establish the availability or behavior of the
other.

For ordinary Markdown reading or editing, use headless filesystem tools
instead. If the CLI or app is unavailable, continue with that file-based path
when it satisfies the request and leave app rendering, plugin reload, or UI
state unverified. Do not install Obsidian or a CLI as a substitute; installation
requires a separate explicit user request and approval.

## LLM Wiki vault contract

When working in `<VAULT>`, treat current repository files
and fresh verification as authoritative and the local vault as durable project
memory. Do not recreate the LLM Wiki structure from memory or an old prompt.

- Do not run `ob sync` unless the user explicitly requests or approves sync.
- Read only the relevant index or schema needed for the requested change. Do
  not automatically follow every linked workflow, content index, log index, or
  dated log.
- Preserve the existing Korean folder and wikilink structure; classify note responsibilities with `semantic_role` instead of renaming folders.
- Repository notes live under `Repositories/<repo>/` and start at `_index.md`.
- `원본 문서/` is the raw `mirror_copy` layer; do not rewrite it into summaries.
- Global agent configuration lives under `전역 에이전트 설정/` and is a redacted reproducibility domain, not a secrets backup.
- Never write tokens, credentials, private keys, auth/session data, or unredacted
  secret-bearing configuration into the vault.
- For global agent/skill configuration, read only the relevant redacted index
  or manifest needed by the explicit task; do not chain-read unrelated docs.

## Command reference

After confirming the command and app are available, run `obsidian help` to
inspect the installed command set. Full docs: https://help.obsidian.md/cli

## Syntax

**Parameters** take a value with `=`. Quote values with spaces:

```bash
obsidian create name="My Note" content="Hello world"
```

**Flags** are boolean switches with no value:

```bash
obsidian create name="My Note" silent overwrite
```

For multiline content use `\n` for newline and `\t` for tab.

## File targeting

Many commands accept `file` or `path` to target a file. Without either, the active file is used.

- `file=<name>` — resolves like a wikilink (name only, no path or extension needed)
- `path=<path>` — exact path from vault root, e.g. `folder/note.md`

## Vault targeting

Commands target the most recently focused vault by default. Use `vault=<name>` as the first parameter to target a specific vault:

```bash
obsidian vault="My Vault" search query="test"
```

## Common patterns

```bash
obsidian read file="My Note"
obsidian create name="New Note" content="# Hello" template="Template" silent
obsidian append file="My Note" content="New line"
obsidian search query="search term" limit=10
obsidian daily:read
obsidian daily:append content="- [ ] New task"
obsidian property:set name="status" value="done" file="My Note"
obsidian tasks daily todo
obsidian tags sort=count counts
obsidian backlinks file="My Note"
```

Use `--copy` on any command to copy output to clipboard. Use `silent` to prevent files from opening. Use `total` on list commands to get a count.

## Plugin and theme development

When the explicit task requires app-backed reload, console, DOM, screenshot,
CSS, JavaScript, or mobile-emulation checks, read
[references/plugin-theme-debug.md](references/plugin-theme-debug.md). Do not
load that reference for ordinary note-file work.
