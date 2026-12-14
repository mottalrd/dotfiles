# tmux in iTerm2

Every new iTerm2 tab opens inside tmux. This file explains the design and how to use it. It applies to every machine that uses these dotfiles.

## Design

- Each new iTerm2 tab starts its own **throwaway session**. The snippet is in `runcom/.zshrc`, just before oh-my-zsh loads.
- The throwaway session has `destroy-unattached on`. tmux deletes it when no tab shows it.
- **Project sessions** come from `go*` commands, such as `gomanager` or `gom`. `__go_open` in `system/.private` makes them. They keep the default `destroy-unattached off`, so they last.
- Inside tmux, `__go_open` runs `tmux switch-client`. The tab moves to the project session, and tmux deletes the throwaway session.
- The snippet skips these cases:
  - The shell already runs inside tmux (`$TMUX` is set).
  - The terminal is not iTerm2, for example Terminal.app or VS Code.
  - stdin or stdout is not a terminal, for example `zsh -ic '...'` from a script or Claude Code.
  - tmux is not installed.

## Detach and close

- Detach in a throwaway tab (`Ctrl+b d`): tmux deletes the session, and the tab closes.
- Close a throwaway tab: tmux deletes the session and the processes in it, the same as a normal tab.
- Detach from or close a project-session tab: the session keeps running. Go back to it with `go<name>` or `Ctrl+b s`.
- A session ends while a tab shows it (`exit` in its last pane, or `kill-session`): `detach-on-destroy no-detached` in `tmux/.tmux.conf` moves the tab to a session that no tab shows. The tab closes only if there is none.
- If tmux fails to start, the tab stays open as a plain shell.

## Keep a session

To keep a throwaway session after you detach:

1. Press `Ctrl+b :` and run `set destroy-unattached off`.
2. Press `Ctrl+b $` and give the session a name.
3. Detach with `Ctrl+b d`. The session keeps running.

To start a new lasting session from inside tmux:

```zsh
command tmux new-session -d -s <name> -c "$PWD" && command tmux switch-client -t =<name>
```

Use `command tmux` in scripts and commands. The oh-my-zsh tmux plugin wraps `tmux`.

## Dashboard

The built-in tree view shows all sessions with a live preview.

| Keys | Action |
|---|---|
| `Ctrl+b s` | Show all sessions |
| `Ctrl+b w` | Show all sessions with their windows |
| `Enter` | Go to the selected item. If another tab already shows that session, focus that tab. |
| `x` | Kill the selected item |
| `/` | Filter by name |
| `q` or `Esc` | Close the view |

Each open throwaway tab shows as one row.

`Enter` follows the same rule as the `go*` commands, so two tabs never show the same session. `tmux/.tmux.conf` rebinds `s` and `w` to run `bin/tmux-goto`:

- If another tab already shows the chosen session, iTerm2 focuses that tab and moves it to the chosen window.
- The tab you opened the dashboard from stays on its throwaway session. Close it when you are done.
- If several other tabs show the session, the script focuses the first one that tmux lists.
- If that tab is not an iTerm2 tab, or the focus fails, this tab switches, as by default.
- A pick inside your own session switches in place.

To restore the default dashboard:

1. Delete the two `bind` lines from `tmux/.tmux.conf`.
2. Run `command tmux bind s choose-tree -Zs \; bind w choose-tree -Zw`. `source-file` alone does not restore the defaults in a running server.

## Key conflict

tmux uses `Ctrl+b` as its prefix. In a tmux tab, `Ctrl+b` no longer moves the cursor back one character. Press `Ctrl+b` twice to send it to zsh, or use `←`.

## Rejected: oh-my-zsh plugin autostart

The plugin's `ZSH_TMUX_AUTOSTART` puts every tab into one shared session (`HOME`). These problems ruled it out:

- `exit` in one tab closes every tab. `__go_open` runs `cd` in the shared pane, so later new tabs open in the project folder. Keystrokes show in every tab.
- `ZSH_TMUX_AUTOQUIT` runs `exit` however tmux ends. With iTerm2 "Close Sessions On End" on, any tmux failure makes new tabs close with no error.
- The plugin attaches by folder name without `=`. A tab opened in `~/Workspace/manager` can match the project session `manager-<hash>` by prefix.

## Rollback

1. Delete the snippet from `runcom/.zshrc`.
2. Open a new tab.

If iTerm2 tabs fail to open, use Terminal.app to make the fix. The snippet does not run there.
