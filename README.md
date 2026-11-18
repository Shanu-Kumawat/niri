# Niri configuration

The active config is `config.kdl`. It only includes the modules below; niri
watches included files and hot-reloads when any of them change.

| File | What lives there |
|---|---|
| `conf.d/10-input.kdl` | Keyboard (Caps→Esc, repeat), touchpad/mouse/trackpoint |
| `conf.d/20-layout.kdl` | Gaps, column widths, decorations, shadows, struts |
| `conf.d/30-appearance-and-shell.kdl` | Hotkey overlay, cursor, animations, blur, Noctalia startup, debug |
| `conf.d/40-rules.kdl` | All window/layer rules, in their original order |
| `conf.d/50-binds.kdl` | Every key binding, grouped by purpose |

## Common commands

```sh
niri validate                       # check the active config
niri validate -c config.kdl.new     # check a candidate before swapping
```

Reload the running compositor and Noctalia with `Ctrl+Alt+Mod+R`.

## Editing notes

- Includes work only at the top level of `config.kdl`.
- Include order matters: settings from later files can override earlier ones.
- Window rules are processed in order; keep their order in `40-rules.kdl`.
- All binds stay in one file so duplicate keys are easy to spot.

## Git

This directory is a Git repo. The first commit is the original monolithic
config; the second commit is the modular split. To see the original file:

```sh
git show HEAD~1:config.kdl
```
