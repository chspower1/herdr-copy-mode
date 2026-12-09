# Copy Mode for Herdr

[한국어](README.ko.md)

Find a line in terminal scrollback and copy it with Vim keys. Switch panes and come back to the same cursor and selection.

![Copy Mode selects three lines and copies them in Herdr](media/demo.gif)

[Download the demo as MP4](https://raw.githubusercontent.com/chspower1/herdr-copy-mode/main/media/demo.mp4)

## Install

Ask your agent to read `~/.config/herdr-app/AGENTS.md` and follow the [installation recipe](RECIPE.md). It installs the mod, merges the shortcuts, and connects the mod to a pane header in your personal layout.

## Use it

- Press `Ctrl+Shift+[` to enter Copy Mode. Move with `h` `j` `k` `l` and search with `/` or `?`.
- Select characters with `v` or lines with `V`. Press `y` to copy and keep navigating, or `Enter` to copy and exit.

[Full key reference](mods/copy-mode/README.md) · Tested with Herdr app 0.1.21 on Linux
