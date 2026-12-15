# Vault settings

When writing files directly, follow the vault's settings in its [configuration folder](https://help.obsidian.md/configuration-folder), `.obsidian` unless the user changed it. Read these files without editing them. A missing file or key means the default. When Obsidian is running, the obsidian-cli skill's `create template=` and `daily` commands apply these settings for you.

- `app.json` `useMarkdownLinks`: `true` means internal links are Markdown links with the extension and spaces as `%20`, e.g. `[Note Name](Note%20Name.md)`. The default, `false`, means wikilinks.
- `app.json` `newLinkFormat`: `shortest` (default) uses the file name when it's unique in the vault, `relative` a path from the note, and `absolute` a path from the vault root.
- `app.json` `attachmentFolderPath`: where new attachments go. `/` (default) is the vault root, `./` the note's folder, `./Attachments` a subfolder of the note's folder, and any other value a folder path from the vault root.
- `app.json` `newFileLocation`: where new notes go. `root` (default) is the vault root, `current` the folder of the note the user is in, and `folder` the folder in `newFileFolderPath`.
- `templates.json` `folder`: the folder for templates.
- `daily-notes.json` `folder`, `format` and `template`: where daily notes go (the new-note location when `folder` is empty), the Moment.js date format for their names (default `YYYY-MM-DD`, which can include folders, e.g. `YYYY/MM/YYYY-MM-DD`), and the template to start from.

Established paths and folder structure in `<VAULT>` still take precedence over these defaults; see the Safety and scope section of the skill.
