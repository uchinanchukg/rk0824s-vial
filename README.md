# RK0824S macropad (Vial)

Vial layout for my 8-key RK0824S macropad (2 rows of 4). It works on both Windows and macOS: one key switches between a Windows layer and a Mac layer, and holding it shows extras for the current OS.

## Files
- `rk0824s-vial.vil`: the layout, exported from the Vial app. Load it with **File → Load saved layout**.
- `layout-os-layers.json`: the same layout as raw keycodes, read directly from the pad.
- `backup-before-os-layers.json`: the original layout before these changes.

## The switch key (top right)
- **Tap:** switch between Windows and Mac.
- **Hold:** show the extras layer for the current OS.

It is a tap dance (TD0 on Windows, TD1 on Mac) with a 200 ms tapping term. The pad always starts on Windows when plugged in, so tap it once after plugging into the Mac.

## Layers

### 0: Windows (default)
| Ctrl+A | Ctrl+S | Ctrl+F | Switch (TD0) |
|---|---|---|---|
| Ctrl+Z | Ctrl+X | Ctrl+C | Ctrl+V |

### 1: Mac
| Cmd+A | Cmd+S | Cmd+F | Switch (TD1) |
|---|---|---|---|
| Cmd+Z | Cmd+X | Cmd+C | Cmd+V |

### 2: Windows extras (hold the switch key on Windows)
| Vol − | Vol + | Mute | *(held)* |
|---|---|---|---|
| Play/Pause | Screenshot (Win+Shift+S) | Teams mute (Win+Alt+K) | Lock (Win+L) |

### 3: Mac extras (hold the switch key on Mac)
| Vol − | Vol + | Mute | *(held)* |
|---|---|---|---|
| Play/Pause | Screenshot (Cmd+Shift+4) | Teams mute (Cmd+Shift+M) | Lock (Ctrl+Cmd+Q) |

Layers 4 to 7 are empty. RGB is off; the stock firmware cannot change lighting per layer.

## Notes
- Vial stores macros as plain text on the pad, so keep passwords and personal text out of them.
- Teams mute on Mac only works while Teams is the active window. On Windows, Win+Alt+K works in Teams calls without focus.
