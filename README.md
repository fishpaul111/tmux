# tmux workflow

## Installation and upgrades

Use a current stable tmux for fzf's native floating pickers. On Ubuntu 22.04,
the distribution package is older; tmux 3.8a can be built from the
[official release](https://github.com/tmux/tmux/releases/tag/3.8a) and installed
under `~/.local` without replacing the distribution package:

```sh
sudo apt-get install build-essential pkg-config libevent-dev libncurses-dev bison
curl -fLO https://github.com/tmux/tmux/releases/download/3.8a/tmux-3.8a.tar.gz
echo 'fabf29af2d69e2760f3d07aed912f281907290a25ec4459e31e4b8cff154d0c9  tmux-3.8a.tar.gz' | sha256sum -c -
```

Only after the checksum passes, extract and build:

```sh
tar -xzf tmux-3.8a.tar.gz
cd tmux-3.8a
./configure --prefix="$HOME/.local"
make -j2
make install
```

Verify that `~/.local/bin` is in `PATH`. Restart the shell
or run `rehash` after installation. `tmux -V` reports the binary version;
`tmux display-message -p '#{version}'` reports the running server version.
Upgrading the binary does not upgrade existing servers or their sessions.
Save work and close old sessions normally before starting a replacement server.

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
| Prefix, `Shift+h/k` or `Shift+j/l` | Swap the active pane backward or forward in pane order, wrapping at the ends. Focus follows the moved pane. |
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

[TPM](https://github.com/tmux-plugins/tpm) manages the tmux plugins, including minimal-tmux-status. Keep Continuum last in the plugin list so the status-bar theme doesn't overwrite its autosave hook.

- **Add:** Run `configtmux`, add `set -g @plugin 'owner/repo'` above the final TPM `run` line, save, and run `reloadtmux`. Then press **Prefix, Shift+i** to install it.
- **Update:** Press **Prefix, Shift+u** and enter `all` or the displayed name of one plugin.
- **Remove:** Delete the plugin declaration, run `reloadtmux`, then press **Prefix, Alt+u** to remove its files.
- **Update the Neovim side of the navigator:** Run `:Lazy update vim-tmux-navigator` inside Neovim. TPM does not update Neovim plugins.
