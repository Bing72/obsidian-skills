# Plugin and Theme Debugging

Use these commands only after confirming that the `obsidian` command and a
running Obsidian app are available. They operate on app state; do not treat a
headless file edit as evidence that these checks passed.

## Develop and test cycle

1. Reload the changed plugin:

   ```bash
   obsidian plugin:reload id=my-plugin
   ```

2. Check errors and repeat the reload after fixes:

   ```bash
   obsidian dev:errors
   ```

3. Verify the relevant UI with a screenshot or DOM inspection:

   ```bash
   obsidian dev:screenshot path=screenshot.png
   obsidian dev:dom selector=".workspace-leaf" text
   ```

4. Check console errors or warnings relevant to the change:

   ```bash
   obsidian dev:console level=error
   ```

## Additional commands

Run JavaScript in the app context:

```bash
obsidian eval code="app.vault.getFiles().length"
```

Inspect a CSS property:

```bash
obsidian dev:css selector=".workspace-leaf" prop=background-color
```

Toggle mobile emulation:

```bash
obsidian dev:mobile on
```

Run `obsidian help` for the installed command set, including any available CDP
or debugger controls.
