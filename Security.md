# Security

Polaris runs inside Herdr and uses your computer's own tools. Treat it like any other program on your Mac that can read and change your files.

## What runs on your computer

| Mod | Runs or reads | Network |
|---|---|---|
| `polaris-explorer` | `find`, `stat`, `test`, `cp`, `mv`, `osascript`. No shell; paths are passed as arguments. | None |
| `polaris-obsidian-vault` | `grep` for search. Reads and writes notes in your vault. | Installs `@mermaid-js/mermaid-cli` 12.2.0 (pinned) from npm the first time a diagram is drawn |
| `polaris-extensions` | The `claude` CLI. Reads marketplace sources you add. | Only `https://` marketplace URLs, through the `claude` CLI |
| `polaris-preview` | Starts Chrome with a debugging port on `127.0.0.1` and talks only to that address. | Local only. It accepts only `localhost`, `127.0.0.1`, or `[::1]` addresses |
| `polaris-timeline` | Reads Claude Code transcript files. | None |
| `polaris-todo-vault`, `polaris-obsidian-vault` (views) | Reads and writes the to-do and note files in the vault. | None |

Polaris does not collect or send your files, notes, prompts, or usage to the authors or to any server they run. There is no Polaris server.

Some features use the network on purpose, as listed above. Herdr itself, Chrome, Obsidian, and the `claude` CLI follow their own network behavior, which Polaris does not control.

## What Polaris does to protect you

- **Explorer writes only on your action.** It writes when you rename, paste, or move to the Trash, and Move to Trash asks first.
- **No shell.** Commands are run with argument arrays, so paths are not interpreted by a shell.
- **Trash, not delete.** Move to Trash goes through Finder, so **Put Back** can restore the items.
- **No overwriting.** Paste adds `_copy` when a name exists.
- **Symlinks are not followed.** A paste refuses a folder that contains a symlink.
- **Paths with `..` are refused** in Explorer navigation.
- **Plugin installs need a second click** to confirm.
- **Preview is local only.** It accepts only addresses on this computer.

## What you should do

- Grant macOS permissions only when a feature needs them, and check the prompts.
- Add only marketplaces you trust. Polaris accepts only `https://` marketplace URLs, but a plugin can still run code once installed.
- Do not point Preview at a server you do not control.
- Report security problems privately, as described in [SECURITY.md](https://github.com/yogacp/polaris/blob/main/SECURITY.md), not in a public issue.

## Forks, clones, and modified builds

This repository is open source under the MIT license (see `LICENSE`). Anyone may copy, change, build, and run it.

**If you clone this repository, modify it, or run a version that someone else built, you are the only one responsible for that version.** That includes any server you set up yourself, any change that sends your data to a host, and anything that happens as a result, such as data loss, leaked files or credentials, security incidents, or wrong behavior.

The authors and contributors of Polaris are **not responsible** for any such modified or third-party version, its hosting, or its consequences. Polaris is provided "as is", without warranty of any kind, as stated in the MIT license.

Polaris is designed for local, single-user use on one Mac. Running it on a network, exposing it to the internet, or putting it behind a public URL is outside the design, and the risk is yours.

Official builds come from the [repository](https://github.com/yogacp/polaris). Check the code before you use a copy from anywhere else.
