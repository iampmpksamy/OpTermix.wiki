# Using OpTermix

## Basics

- **+** (top right): a terminal, any installed agent, a new space or a git worktree.
- **Files / Changes** (top right): the space's folder and its Git changes with diffs.
- **Add machine** (sidebar): pick a host from `~/.ssh/config` or type `user@host[:port]`.
- Closing the window leaves terminals running; closing a pane or tab ends its terminals.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl+Shift+P | command palette (every command with its shortcut) |
| Ctrl+Shift+T | new tab |
| Ctrl+Shift+O / Ctrl+Shift+E | split right / split down |
| Ctrl+Shift+W | close tab |
| Alt+] / Alt+[ | next / previous tab |
| Ctrl+Shift+N | new space |
| Ctrl+Shift+B | sidebar |
| F2 | rename tab |
| Ctrl+Shift+H | find file names and text in the space |
| Ctrl+S / Ctrl+F / Ctrl+G | editor: save / find / go to line |

Full list: [KEYBOARD-SHORTCUTS.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/KEYBOARD-SHORTCUTS.md)

## Files, editor and Git

- Right-click a file or folder: open in the editor, open a terminal there, copy its path, create, rename, duplicate, delete (to the Recycle Bin / Trash, after asking) or reveal it.
- The editor asks before replacing a file that changed on disk meanwhile; line endings are kept.
- Changes: **+** stages, **−** unstages, **↺** discards (after asking); Commit takes only what is staged.
- On another machine (SSH) the editor, Files panel, Changes and search work on that machine.

## Agents

Settings → Agents lists the coding agents found on each machine. Agent status shows which ones are working, waiting or need you.

## Settings worth knowing

- **Settings → Machines → Diagnose:** versions, round-trip time and system facts, with a copyable report (no host or user names).
- **Settings → Updates → Check GitHub:** looks for newer OpTermix releases only when you press it. No automatic updates.
- **Settings → Ecosystem:** pair with your Hub, choose what it may do, see devices, sync conflicts and the connector's audit history.
- Telemetry is off; feedback is never sent.
