# Astur — Tiling Window Manager for Windows

A free, portable tiling window manager for Windows 10 and 11, written in Rust.

[![GitHub release](https://img.shields.io/github/v/release/Page011/Astur)](https://github.com/Page011/Astur/releases/latest)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Website](https://img.shields.io/badge/website-astur.app-366382)](https://astur.app)
[![Built with Rust](https://img.shields.io/badge/built%20with-Rust-orange.svg)](https://www.rust-lang.org)
[![Platform: Windows 10/11](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D6.svg)](https://github.com/Page011/Astur/releases/latest)

![Astur tiling windows with a status bar on a live Windows desktop](https://astur.app/astur-showcase-poster.webp)

> See it in motion: [watch the demo clip](https://astur.app/#showcase) on the website.

## Features

- Windows tile themselves as you open them, in 10 layouts: dwindle, master,
  columns, rows, grid, monocle, scrolling, vertical scrolling, mosaic and floating.
- 10 workspaces, up to 20.
- Hold Alt and drag anywhere on a window to move it, or right-drag to resize it.
- A status bar on every monitor: RSB, which you can restyle and give your own
  widgets ([how](https://github.com/Page011/Astur/blob/main/rsb/docs/tutorial.md)),
  Astur's own bar from 2.5, [YASB](https://github.com/Page011/Astur/blob/main/integrations/yasb/README.md),
  or none. Upgrading from 2.5 keeps the bar you had.
- A launcher with file search, and a system menu for power and Settings.
- A Settings app: changes apply at once. Or edit the commented config,
  `%APPDATA%\Astur\astur.conf`. When `astur-settings.exe` is absent (portable
  build), opening Settings opens `astur.conf` in your default editor.
- Game mode (`Alt+Shift+P` or automatic on fullscreen apps) pauses all hotkeys,
  mouse hooks and tiling with a brief translucent on-screen toast.
- Optional background mode (`tray_icon = false`), login auto-launch
  (`auto_launch = true`), and GitHub release updates (`auto_update`).

## Install

Download from the [latest release](https://github.com/Page011/Astur/releases/latest):

- **Installer (recommended):** `Astur-Setup-<version>.exe`. Installs for you
  only, no admin needed, with Settings and RSB. Starts Astur when you sign in
  (untick that if you don't want it).
- **Portable:** `astur-windows-x64.exe`. One file, no Settings app. Put
  `rsb.exe` from the same release next to it for RSB; without it Astur shows its
  own bar.

Quit: right-click the tray icon > **Quit**. If you hide the tray icon with
`tray_icon = false` in `astur.conf`, set `tray_icon = true` (hot-reloads the
icon back without restarting) before clicking **Quit**.

## Keys

Alt is Left Alt. Change it in Settings > Shortcuts.

| Keys | Action |
|---|---|
| Alt + drag | Move a window (right-drag: resize) |
| Alt+Space | Launcher and file search |
| Alt+Shift+Space | System menu: power, Settings, reload |
| Alt+J / Alt+K | Focus next / previous window |
| Alt+arrows | Focus that way (with Shift: move the window) |
| Alt+H / Alt+L | Shrink / grow |
| Alt+Y | Next layout |
| Alt+F | Float / tile the window |
| Alt+W | Close the window |
| Alt+Shift+P | Pause / resume hotkeys and tiling (game mode) |
| Alt+1 ... Alt+0 | Workspace 1 to 10 (with Shift: take the window along) |

Every other key and option is in Settings, and commented in `astur.conf`.

### Optional Hyprland shortcuts

Merge the [example settings](integrations/hyprland/astur.conf) into your config
for five workspaces per monitor. Preserve any other shortcuts you use on the
same `extra_hotkeys` line. The example moves game mode to Ctrl+Alt+Shift+P.

Set `follow_window_on_move = false` to keep focus on the source workspace when
you send a window with Alt+Shift+number, `move_to_workspace` or IPC `move`.
The default is `true`.

| Example shortcut | Action |
|---|---|
| Alt+Shift+H/J/K/L | Focus left, down, up or right |
| Alt+Shift+[ or ] | Focus the previous or next window |
| Alt+Shift+Enter | Promote the window to the first tile in Dwindle |
| Alt+Shift+T | Toggle floating |
| Alt+Shift+P | Pin or unpin a floating window across workspaces on its monitor |
| Alt+M / Alt+Shift+M | Minimize / restore the last minimized window here |
| Alt+Shift+F | Maximize or restore |
| Alt+Q | Close |
| Alt+- / Alt+= | Decrease or increase width by 50 pixels |
| Alt+Shift+- / Alt+Shift+= | Decrease or increase height by 50 pixels |
| Alt+Shift+X / Alt+Shift+Y | Swap sides / rotate the focused split |
| Alt+Shift+G | Start or dissolve a group |
| Ctrl+Alt+Shift+Arrow | Pull the neighboring window into the group |
| Alt+[ / Alt+] | Select the previous or next tab |
| Alt+Semicolon | Remove the active tab from its group |

The split and group shortcuts work in Dwindle. Resizing uses the nearest
split along the requested axis. If a window already spans that axis, the
shortcut leaves it alone. Change the signed pixel arguments of `resize_width`
and `resize_height` to adjust the step.

To group two windows, focus one, press Alt+Shift+G, then press
Ctrl+Alt+Shift+Arrow toward the other. If only the neighbor has a group,
the focused window joins it. Click a tab or use the brackets to switch.
Moving or resizing a group affects its whole tile. Sending a window to a
workspace or floating it removes just that tab. A group dissolves when one
member remains. Groups and split overrides last for the current session.

Float a window before pinning it. A pin keeps the window on its monitor as
you change workspaces. Other windows can still cover it. Tiling it again,
sending it silently to a hidden workspace or restarting Astur clears the pin.

### Background, updates and game mode (`astur.conf`)

| Key | Default | Description |
|---|---|---|
| `tray_icon` | `true` | Show the tray icon (`false` hides it while Astur keeps running). Hot-reloaded. |
| `auto_launch` | `false` | Start Astur at Windows sign-in via `HKCU\...\Run`. Hot-reloaded. |
| `auto_update` | `off` | Check GitHub releases on startup and every 24 h: `off` (`false`), `notify` (prompt to install), or `install` (`true`, silent install for both portable and installer builds). |
| `auto_update_repo` | `Page011/Astur` | GitHub `owner/repo` checked when `auto_update` is enabled. Run `astur.exe --check-update` to check on demand. |
| `pause_hotkey` | `MOD+SHIFT+P` | Toggle game mode (passes all input including Left Alt through to apps and suspends tiling; press again to resume; empty disables). |
| `auto_pause_fullscreen` | `false` | Pause automatically when a borderless or exclusive fullscreen app is focused, and resume when you leave it. |

Disable built-in desktop extras completely with `launcher_enabled = false` and
`status_bar = none` (Astur skips launcher indexing and bar stats polling while
disabled). Extra hotkeys and the IPC pipe also expose `toggle_pause`, `pause`,
`resume` and `check_update`; `system_setup_items` accepts `pause`.

Alt+Y steps through the layouts in `layout_cycle`: in Settings > Layout, tick
the corner box of each layout to keep and drag them into order. Widgets and
scripts can read the active layout
([format](integrations/yasb/README.md#layout-and-workspace-state)).

## Build

Needs Windows, [Rust stable](https://rustup.rs) (MSVC) and the Visual Studio C++
Build Tools. Build in PowerShell: in Git Bash, its own `link` can shadow MSVC's.

```powershell
git clone https://github.com/Page011/Astur
cd Astur
cargo build --release    # astur.exe and astur-settings.exe
cd rsb
cargo build --release    # rsb.exe: copy it next to astur.exe
```

Tests and checks: [CONTRIBUTING.md](CONTRIBUTING.md).

## Help

Run `%LOCALAPPDATA%\Programs\Astur\Astur.exe --check` in a terminal (portable:
`astur-windows-x64.exe --check`) and attach the report it saves
(`astur-check.txt`, in the config folder) to an [issue](https://github.com/Page011/Astur/issues).

## Licence

Apache-2.0, see [LICENSE](LICENSE). Created and maintained by **Nigel**. Astur is
an independent project, not affiliated with any other window manager.

## Star History

<a href="https://www.star-history.com/?repos=page011%2Fastur&type=date&legend=bottom-right">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=page011/astur&type=date&theme=dark&legend=bottom-right" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=page011/astur&type=date&legend=bottom-right" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=page011/astur&type=date&legend=bottom-right" />
 </picture>
</a>
