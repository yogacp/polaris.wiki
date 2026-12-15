# Mods

## Previews

<table>
<tr><td width="33%"><img src="https://raw.githubusercontent.com/yogacp/polaris/main/layouts/Polaris.png" alt="Polaris layout preview"><br><code>Polaris layout</code></td><td width="33%"><img src="https://raw.githubusercontent.com/yogacp/polaris/main/mods/polaris-explorer/preview.png" alt="polaris-explorer preview"><br><code>polaris-explorer</code></td><td width="33%"><img src="https://raw.githubusercontent.com/yogacp/polaris/main/mods/polaris-obsidian-vault/preview.png" alt="polaris-obsidian-vault preview"><br><code>polaris-obsidian-vault</code></td></tr>
<tr><td width="33%"><img src="https://raw.githubusercontent.com/yogacp/polaris/main/mods/polaris-todo-vault/preview.png" alt="polaris-todo-vault preview"><br><code>polaris-todo-vault</code></td><td width="33%"><img src="https://raw.githubusercontent.com/yogacp/polaris/main/mods/polaris-timeline/preview.png" alt="polaris-timeline preview"><br><code>polaris-timeline</code></td><td width="33%"><img src="https://raw.githubusercontent.com/yogacp/polaris/main/mods/polaris-extensions/preview.png" alt="polaris-extensions preview"><br><code>polaris-extensions</code></td></tr>
<tr><td width="33%"><img src="https://raw.githubusercontent.com/yogacp/polaris/main/mods/polaris-preview/preview.png" alt="polaris-preview preview"><br><code>polaris-preview</code></td><td width="33%"><img src="https://raw.githubusercontent.com/yogacp/polaris/main/mods/polaris-tabs/preview.png" alt="polaris-tabs preview"><br><code>polaris-tabs</code></td><td width="33%"><img src="https://raw.githubusercontent.com/yogacp/polaris/main/mods/polaris-chrome/preview.png" alt="polaris-chrome preview"><br><code>polaris-chrome</code></td></tr>
<tr><td width="33%"><img src="https://raw.githubusercontent.com/yogacp/polaris/main/mods/polaris-status/preview.png" alt="polaris-status preview"><br><code>polaris-status</code></td><td width="33%"><img src="https://raw.githubusercontent.com/yogacp/polaris/main/mods/preview-screen/preview.png" alt="preview-screen preview"><br><code>preview-screen</code></td></tr>
</table>

| Mod | What it does |
|---|---|
| `polaris-explorer` | Folder browser with drag into chats, copy, paste, rename and Trash. See [Explorer](Explorer). |
| `polaris-obsidian-vault` | Read and edit notes from an Obsidian vault, with Mermaid diagrams. |
| `polaris-todo-vault` | A to-do list kept in a Markdown file in the vault. |
| `polaris-timeline` | The prompts sent to the focused Claude Code agent, with its activity. |
| `polaris-extensions` | Claude Code plugins, marketplaces, MCP servers, and skills. |
| `polaris-preview` | A live web page (your dev server) in a headless Chrome, beside the agents. |
| `polaris-tabs` | The tab strip and the panel buttons. |
| `polaris-chrome` | The sidebar brand and footer, with the Appearance dialog. |
| `polaris-status` | The status bar at the bottom. |
| `polaris-bubble` | Agent notifications as a floating glass bubble, plus a system notification when Herdr is in the background. |
| `polaris-machine-monitor-macOS` | The Machine panel: memory pressure over 3 minutes, disk space, and cache and Trash cleanup. macOS only. |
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
