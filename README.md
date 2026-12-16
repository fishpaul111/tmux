# tmux workflow

The config is in [tmux.conf](./tmux.conf). In zsh, run `configtmux` to edit it and `reloadtmux` to apply changes without restarting the server. Outside zsh, reload with `tmux source-file ~/.config/tmux/tmux.conf`.

## Appearance

The built-in Lukin theme uses the [Neovim palette](../nvim/colors/lukin-palette.json): a charcoal status bar, cyan for the active window and pane border, and muted gray for inactive borders. No theme plugin is needed. The theme colors tmux itself, not the programs running inside its panes.

The status bar shows the session name on the left, the window list in the center, and the clock on the right. [tmux-prefix-highlight](https://github.com/tmux-plugins/tmux-prefix-highlight) shows a cyan `PREFIX` badge beside the session name while tmux is waiting for a key after Ctrl+Space.

## Sessions, windows, and panes

- **Session:** a project workspace that keeps running when you detach.
- **Window:** a tab within a session. Use different windows for tasks you don't need to see side by side.
- **Pane:** a split within a window. A common setup is Neovim on the left and a shell on the right, with a second window for logs or tests.

```sh
tmux new -As project       # Create the session or attach if it exists
tmux ls                    # List running sessions
tmux attach -t project     # Reattach to a specific session
```

## Keybindings

Press and release **Ctrl+Space** before keys marked **Prefix**. If the prefix doesn't work, check whether your terminal or input method intercepts Ctrl+Space.

| Key | Action |
|---|---|
| Prefix, `Tab` or `w` | Browse sessions, windows, and panes. `Tab` is written as `C-i` in the tmux config. |
| Prefix, `\|` or `-` | Split left/right or top/bottom in the active pane's working directory. |
| Prefix, `e` | Equalize neighboring panes. |
| Prefix, `q` | Close the active pane after confirmation. |
| Prefix, `Alt+Shift+h/j/k/l` | Swap with the pane to the left/down/up/right. Focus follows the moved pane. |
| `Ctrl+h/j/k/l` (no prefix) | Move between Neovim splits and tmux panes. |
| Prefix, `Ctrl+l` | Send Ctrl+l to the shell to clear the screen. |
| Prefix, `c` | Create a window. |
| Prefix, `n` / `p`, or a number starting at `1` | Switch windows. |
| Prefix, `z` | Zoom or unzoom the active pane. |
| Prefix, `d` | Detach without stopping programs. |
| Prefix, `[` | Enter copy mode for scrollback; press `q` to exit. You can also scroll with the mouse. |
| Prefix, `Ctrl+s` / `Ctrl+r` | Save or restore a layout with tmux-resurrect. Without the prefix, these keys still go to the active program. |

Detaching keeps programs running on the current tmux server. Resurrect can rebuild layouts and working directories after a reboot, but it does not restore arbitrary running process state.

[tmux-continuum](https://github.com/tmux-plugins/tmux-continuum) saves the tmux layout about every 15 minutes while a tmux client is attached and the status bar is visible. Restore is still manual with **Prefix, Ctrl+r**. Continuum does not save Neovim's open buffers, splits, or tabs.

## Work inside the browser

Open the browser with **Prefix, Tab** or **Prefix, `w`**. Use the arrow keys to select a row and `+` / `-` to expand or collapse it.

- **Open:** Press `Enter` on a session, window, or pane.
- **Close:** Highlight a **window** row and press `x`, then confirm. On a session or pane row, `x` closes that item instead.
- **Create:** With no rows tagged, press `:` in the browser, type `new-window -d -t project: -n logs`, and press `Enter`. Replace `project` with the target session name. `-d` keeps you in the browser. Outside the browser, **Prefix, `c`** is quicker.

## Use two monitors

Open a terminal window on each monitor. For unrelated projects, attach to different tmux sessions. For one project with different windows on each screen, use grouped sessions:

```sh
# Monitor 1
tmux new -As project

# Monitor 2, the first time
tmux new -s project-side -t project

# Monitor 2, on later visits
tmux attach -t project-side
```

The two sessions share windows but choose the current window independently. For example, show the editor on monitor 1 and logs on monitor 2. Closing a shared window removes it from both sessions. Attaching both monitors to the exact same session instead makes their window selection follow each other.

## Manage plugins

[TPM](https://github.com/tmux-plugins/tpm) manages the tmux side of [vim-tmux-navigator](https://github.com/christoomey/vim-tmux-navigator), [tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect), and Continuum. Keep Continuum last in the plugin list so other plugins don't overwrite its status-bar autosave hook.

- **Add:** Run `configtmux`, add `set -g @plugin 'owner/repo'` above the final TPM `run` line, save, and run `reloadtmux`. Then press **Prefix, Shift+i** to install it.
- **Update:** Press **Prefix, Shift+u** and enter `all` or the displayed name of one plugin.
- **Remove:** Delete the plugin declaration, run `reloadtmux`, then press **Prefix, Alt+u** to remove its files.
- **Update the Neovim side of the navigator:** Run `:Lazy update vim-tmux-navigator` inside Neovim. TPM does not update Neovim plugins.

### Task notifications

On Linux, if `command -v notify-send` prints nothing, install the package that provides `notify-send` on the system running tmux (usually `libnotify` or `libnotify-bin`). On macOS, the plugin uses the built-in `osascript`.

