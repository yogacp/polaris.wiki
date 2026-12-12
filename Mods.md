# Mods

| Mod | What it does |
|---|---|
| `explorer` | Folder browser with drag into chats, copy, paste, rename and Trash. See [Explorer](Explorer). |
| `obsidian-vault` | Read and edit notes from an Obsidian vault, with Mermaid diagrams. |
| `todo-vault` | A to-do list kept in a Markdown file in the vault. |
| `polaris-timeline` | The prompts sent to the focused Claude Code agent, with its activity. |
| `polaris-extensions` | Claude Code plugins, marketplaces, MCP servers, and skills. |
| `polaris-preview` | A live web page (your dev server) in a headless Chrome, beside the agents. |
| `polaris-tabs` | The tab strip and the panel buttons. |
| `polaris-chrome` | The sidebar brand and footer, with the Look choice. |
| `polaris-status` | The status bar at the bottom. |
| `preview-screen` | Holds the frames for `polaris-preview`. It shows nothing. |

## Obsidian Vault and To-do

Notes from `~/Documents/Obsidian` open in tabs, in read or edit mode. A Mermaid diagram in a note is drawn as a picture. If there is no vault folder yet, the panel shows how to install Obsidian and create one.

The to-do list is `~/Documents/Obsidian/TODO/todo.md`, so the same list shows in Obsidian.

## Timeline

The prompts sent to the focused Claude Code agent, with its activity under each one.

## Extensions

Claude Code's plugins, the marketplaces they come from, the MCP servers they declare, and the skills on disk. Browse the catalogue and install a plugin. Install and remove need a second click to confirm.

## Preview

Your dev server in a panel, live. Click, scroll, and type in it. It accepts only addresses on this computer (`localhost`, `127.0.0.1`, or `[::1]`).

## Repository layout

- `layouts/`: the layout.
- `mods/`: one folder per mod, each with a `RECIPE.md` that describes what it shows and does.
- `tests/`: Node tests that run without Herdr (`npm test`).
