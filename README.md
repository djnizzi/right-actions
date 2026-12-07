# Right Actions for MediaMonkey

[![Latest release](https://img.shields.io/github/v/release/djnizzi/right-actions?label=release&sort=semver)](https://github.com/djnizzi/right-actions/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/djnizzi/right-actions/total)](https://github.com/djnizzi/right-actions/releases)
[![MediaMonkey](https://img.shields.io/badge/MediaMonkey-5.0%2B-1f6feb)](https://www.mediamonkey.com/)
[![Platform](https://img.shields.io/badge/platform-Windows-lightgrey)](#install)

![The Right Actions cover: a large orange plus badge, the add-on name, and a
MediaMonkey window with the new plus button boxed in the right
reactions toolbar](docs/rightactions-cover.jpg)

A MediaMonkey 5 add-on that puts a **+** button in the right-hand toolbar, so
you can keep MediaMonkey's own actions there.

MediaMonkey draws that toolbar strip from static markup and offers no UI to
customise it. This add-on inserts a button into the strip with
`uitools.addToolButton` — the call the host uses for its own tool buttons — and
beside it the actions you chose.

## Install

1. Download `RightActions.mmip`.
2. In MediaMonkey: **Tools → Extensions → Add…**, choose the file, then restart.

## Use

Click **+**, filter or scroll the list, tick the actions you want, press OK. The
icons appear at the right of the toolbar, in the order you picked them.

Each icon follows its action's own state, so it greys out when the action is
disabled — the same thing MediaMonkey's custom toolbar does for its buttons.

There is no limit on how many actions you add: the toolbar strip makes room for
them as it grows.

## What it does not do

It never writes `toolbarItems`. That setting is the custom toolbar, which draws
a row of its own; this add-on only adds buttons to the strip that already
exists.

## Build

```bash
node tools/build-mmip.js
```

Packages `RightActions.mmip` from the sources, then opens the archive and
checks it entry by entry.

## Layout

| File | What it is |
| --- | --- |
| `info.json` | Add-on manifest |
| `init.js` | The toolbar strip and the picker |
| `rightActions.js` | Action catalog and saved selection |
| `skin/icon/rightPlus.svg` | The + button in the toolbar |
| `skin/icon/rightActions.svg` | The add-on logo |
| `tools/build-mmip.js` | Packaging |

## Notes

The picker is drawn inside the main window rather than in a dialog window. A
separate window came up visible but took no mouse input at all on a borderless
skin — no clicks, no wheel, only the keyboard — while the main window accepts
the mouse normally. Keeping the picker in that document also lets it read
MediaMonkey's `actions` registry directly.

The ticks are MediaMonkey's own `Checkbox` control, so they are drawn by the
skin rather than by the browser.

Both icons are SVG drawn at whatever size each place asks for: `rightPlus.svg`
is the toolbar button, `rightActions.svg` is the add-on logo. Neither has a fill
of its own: their paths carry `class="textColor"`, the way MediaMonkey's own
icons do, so the skin colours them and they follow light and dark themes instead
of freezing a colour from the artwork.

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

---

2026 · made with ❤️ by NiZ Design
