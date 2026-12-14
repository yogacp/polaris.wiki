# Getting started

## Requirements

- **Herdr desktop app**, on macOS for the full set.
- **Google Chrome**, for the Preview panel and for Mermaid diagrams.
- **Claude Code CLI** (`claude`), for Extensions and for the Timeline's transcripts.
- **Obsidian**, optional, for the vault and to-do panels.
- **MesloLGM Nerd Font Mono**, optional. Without it, the layout uses the system monospace font.

## Install

Copy the layout and the mods into Herdr's folder from the repository:

```sh
cp layouts/Polaris.json ~/.config/herdr-app/layouts/
cp -R mods/* ~/.config/herdr-app/mods/
```

If a name is already taken in your Herdr folder, rename the new file or folder, and update the mod names in the layout to match. Then check each mod:

```sh
herdr-app check ~/.config/herdr-app/mods/polaris-explorer
```

Switch to the Polaris layout in Herdr.

## Remove

Delete the copied files. Your own layout stays as it was.

## Look

Open **Appearance** in the footer to change the look:

- **Glass**: 0, 25, 50, 75 or 100 percent. The default is 50%.
- **Background**: Clear, Midnight, Void, Aurora, Nebula or Dusk. Clear keeps the wallpaper.
- **Wallpaper**: a shipped picture, None, or **Add picture** to copy your own PNG, JPEG, GIF or WebP into the backgrounds folder.
- **Focus ring**: on or off.
- **Presets**: save the current choice under a name and switch back to it later. The Polaris preset is the default.

## Paths you may want to change

- **Vault:** `~/Documents/Obsidian`. Change `VAULT_RELATIVE` in `mods/polaris-obsidian-vault/setup.js`.
- **To-do:** `~/Documents/Obsidian/TODO`. Change `TODO_RELATIVE` in `mods/polaris-todo-vault/todo-core.js`.
