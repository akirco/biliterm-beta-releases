# biliterm beta builds

Beta builds of **biliterm**, a Bilibili terminal client built on
[OpenTUI](https://github.com/anomalyco/opentui). The source repository is
private; this one only carries the built binaries.

## Download

Every release has one asset,
`biliterm-<tag>-x86_64-unknown-linux-gnu.tar.gz`. Grab it from the
[releases page](../../releases), then:

```sh
tar -xzf biliterm-<tag>-x86_64-unknown-linux-gnu.tar.gz
./biliterm
```

The OpenTUI native library is linked in, so the archive holds nothing but the
binary. It is built on Ubuntu 24.04 and needs glibc 2.39 or newer; on an older
distribution, build it yourself.

## What to expect

- Sign-in is a QR code drawn in the app, scanned with the Bilibili phone app.
  The cookie jar is written to `~/.config/biliterm/cookies.json` (mode `0600`).
- Pages are cached under `~/.cache/biliterm/pages` for an hour by default; the
  settings tab changes that.
- `Space` plays the selected video in `mpv`, which has to be on `PATH`. The
  built-in player draws in the terminal itself.
- These are beta builds: the UI still changes between tags, and the settings
  file is not guaranteed to keep its shape.
