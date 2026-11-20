<img width="1710" height="988" alt="20260802_22h26m45s_grim" src="https://github.com/user-attachments/assets/1db58832-c4ec-4d94-a790-40de4782d4f2" />
<img width="888" height="1408" alt="20260802_22h32m55s_grim" src="https://github.com/user-attachments/assets/89ea3c85-180c-4086-a7f3-6a11d81c0dea" />

# fmpc - Fast MPC Browser
A terminal browser for MPD with fuzzy search and album art.

## Features
* **Cover Art**: Native previews in Kitty, with Sixel and other outputs available through `ueberzugpp`.
* **Flexible Layouts**: Show covers on the right or at the bottom. Kitty centers the cover in either layout.
* **Instant Filtering**: Uses `fzf` for super fast library searching.
* **Batch Selection**: Select multiple tracks or folders with `TAB` to queue them.
* **Synchronization**: Auto-selects the currently playing song on startup & supports follow-focus mode.
* **Minimalist UI**: Simple ANSI colors with grey dividers for a cleaner terminal aesthetic.

## Dependencies
| Dependency | Role |
|---|---|
| `mpd` | Music daemon — manages playback and your library |
| `mpc` | CLI client used internally to control MPD |
| `fzf` | Fuzzy finder powering the search and browser UI |
| Kitty (`kitten icat`) | Default cover preview |
| `ueberzugpp` | Only needed for Sixel, iTerm2, X11, Wayland, or Chafa output |
| `ffmpeg` | Extracts embedded cover art. The bottom layout with `ueberzugpp` also uses `ffprobe`. |
| Nerd Fonts | Required for icons in the UI |

## Installation

1. Clone the repository:
```bash
git clone https://github.com/ahloiscreamo/fmpc && cd fmpc
```

2. Run the install script:
```bash
bash install.sh
```

> **Note:** A custom install location can be passed as an argument: `bash install.sh /custom/path`.
> For contributors, `--dev` installs via symlinks so edits to the repo take effect immediately.

3. Configure fmpc by creating `~/.config/fmpc/config`:
```bash
# vim: set ft=bash:
export MUSIC_DIR="/path/to/your/music"       # use the same directory as MPD
export PREVIEW_POS="right"                   # right|bottom
export PREVIEW_SIZE="50%"

# Kitty is the default.
# export UB_OUTPUT="sixel"                    # sixel|iterm2|x11|wayland|chafa
```

Run fmpc in Kitty for native previews. Leave `UB_OUTPUT` unset or set it to
`kitty`. If you use another output, install `ueberzugpp` and set `UB_OUTPUT`
to match.

The optional offsets (`BOTTOM_OFFSET_Y`, `BOTTOM_H_ADJUST`,
`BOTTOM_MANUAL_ADJUST`, `RIGHT_OFFSET_Y`, and `RIGHT_H_ADJUST`) only apply
to `ueberzugpp` previews.

## Usage

```bash
fmpc
```

### Keybindings

| Key | Action |
|---|---|
| **Enter** | Play highlighted song |
| **Tab** | Select/Deselect multiple songs |
| **Ctrl-x** | Play all selected songs |
| **Ctrl-f** | Search for currently playing song |
| **Ctrl-p** | Toggle play/pause |
| **Ctrl-n** | Next track |
| **Ctrl-b** | Previous track |
| **Ctrl-u** | Update MPD database |
| **?** | Show shortcut help modal |
| **Esc** | Clear search / reset view |
| **Ctrl-q** | Quit |
