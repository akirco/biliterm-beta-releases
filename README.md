# biliterm beta builds

Beta builds of **biliterm**, a Bilibili terminal client built on
[OpenTUI](https://github.com/anomalyco/opentui). The source repository is
private; this one only carries the built binaries.

## install

```
# https://github.com/marcosnils/bin
bin install https://github.com/akirco/biliterm-beta-releases/releases/tag/v0.2.0-beta.1
```
### or

```sh
tar -xzf biliterm-<tag>-x86_64-unknown-linux-gnu.tar.gz
./biliterm
```


## Keys

| Key | Action |
| --- | --- |
| `Tab` / `Shift+Tab` | Switch to the next / previous sidebar page |
| `↑` / `↓` / `←` / `→` | Move the selected item in the right-hand card grid |
| `j` / `k` | Move in a secondary list |
| `n` / `p` | Next / previous page (`热门` / `搜索` / `关注列表` / `收藏内容`) |
| `Shift+n` / `Shift+p` | Next / previous page in the selected user's videos (`关注`) |
| `r` | Refresh the current page |
| `t` | Cycle themes |
| `b` | Toggle border mode / filled-background mode |
| `z` | Cycle the sidebar through left, top, right, bottom for this run (a bar uses 4 card columns) |
| `/` | Jump to Search |
| `Enter` | Open the selected video detail, in the main grid and in the side panes |
| `Space` | Play the selected card in mpv without opening it; on the detail page, play/pause |
| `Ctrl+Space` | Queue every video of the current list (page or side pane) in mpv |
| `Esc` | Return from video detail or a user homepage, otherwise focus the sidebar |
| `?` | Show / hide the shortcut dialog |
| `q` | Quit (press `Esc` first if the search box has focus) |
| Mouse | Click a sidebar item or a card to select it; double click a card to open it |


## What to expect

- Sign-in is a QR code drawn in the app, scanned with the Bilibili phone app.
  The cookie jar is written to `~/.config/biliterm/cookies.json` (mode `0600`).
- Pages are cached under `~/.cache/biliterm/pages` for an hour by default; the
  settings tab changes that.
- `Space` plays the selected video in `mpv`, which has to be on `PATH`. The
  built-in player draws in the terminal itself.
- These are beta builds: the UI still changes between tags, and the settings
  file is not guaranteed to keep its shape.
