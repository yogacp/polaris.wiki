# Explorer

<img src="https://raw.githubusercontent.com/yogacp/polaris/main/mods/polaris-explorer/preview.png" alt="polaris-explorer preview">

Browse the folder of the space you are in. Drag a file or folder into an agent's chat to paste its path.

## Using it

- **Browse:** double-click a folder, or press Enter on it, to open it. The chevron opens a folder with one click. **Up** and the breadcrumb go to any folder you can open, up to `/`.
- **Select:** click selects, `Cmd`/`Ctrl`+click toggles, `Shift` extends, and `Cmd`+A selects all.
- **Drag to a chat:** dragging a row drags the whole selection into a terminal. The paths are pasted without Enter.
- **Filter:** typing in **Filter this folder** searches names in this folder and in its subfolders, six levels deep.
- **Copy and paste:** `Cmd`+C copies files as file references. `Cmd`+V pastes files copied from Finder or from this mod into the folder shown. A name that already exists gets `_copy` before the extension (`a.png` becomes `a_copy.png`). Nothing is overwritten.
- **Right-click:** on a folder, Copy Path, Rename, Open in Terminal, Move to Trash. On a file, Copy, Rename, Move to Trash. On empty space, Open in Terminal and Paste.
- **Delete:** `Delete`, `Backspace`, or Move to Trash asks first, then moves the items to the Trash through Finder. **Put Back** in Finder restores them.

## Watch out

- **Access:** Explorer reads any folder you can open. It writes only when you rename, paste, or move to the Trash.
- **macOS only:** listing uses BSD `stat -f`, and copy, paste, and Move to Trash use `osascript`.
- **Trash permission:** the first Move to Trash asks for Automation permission for Finder. macOS may also ask for access to Desktop, Documents, or Downloads.
- **Search limits:** it skips `Library`, `node_modules`, `.git`, and hidden folders unless Show hidden is on. It stops at depth 6, shows at most 500 results, and times out after 10 seconds.
- **Symlinks** are listed as links and never followed. A paste refuses a folder that contains a symlink.
- **Rename and paste** act on the folder shown, and are disabled while search results are shown.
