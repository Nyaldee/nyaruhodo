# MAGI Launcher

<p align="center">
  <img src="MAGI Launcher.png" alt="MAGI Launcher">
</p>

**English** · [Français](README.fr.md) · [日本語](README.jp.md) · [中文](README.zh-CN.md)

A keyboard-only application launcher for Windows and Linux: press `Ctrl+Space`, type a few letters, press Enter.

## What it does

Type to search your applications, or:

- a **calculation** (`2*(3+4)`) or a **color** (`#3a8ea0`): Enter copies it;
- **anything else**: it runs as in Win+R.

The list also holds MAGI's own tools:

| Tool | |
|---|---|
| **Windows** (`Tab`) | Switch to an open window, close it (`Delete`) or kill it (`Shift+Delete`) |
| **Timer** | `5m`, `90s`, `1h` |
| **Note** | Quick notes, copied with Enter |
| **Copy History** | The texts you copied, kept in memory only, never on disk |
| **Auto-restart** | Relaunches the programs you list as soon as they close |
| **Auto-kill** | Closes the programs you list as soon as they run. Off by default; it starts 10 seconds after being enabled |
| **Recycle Bin** | Browse it, or empty it (`Shift+Enter`) |
| **Eject** | Eject a USB drive |
| **Emoji**, **Theme**, **Font**, media keys | |

`Shift+Delete` is the strong option: killing a File Explorer window also closes the taskbar for a moment, and forcing an ejection can damage a file being written.

## Keys

| Key | Action |
|---|---|
| `↑` `↓`, `←` `→` | Move by one, by ten |
| `Enter` / `Shift+Enter` | Launch / show in its folder |
| `Delete` / `Shift+Delete` | In a tool: remove the entry / all of them |
| `Escape` | Back, then close |
| `Ctrl+1` … `Ctrl+0` | Window size, 10 % to 100 % of the screen width |
| `Ctrl+-` / `Ctrl+=` | Border |

The tray icon's menu turns each function on or off, starts MAGI with your session (**Launch at Startup**), and quits.

**Resize Menu** (Windows, off by default): right-click the edge of any window, where the cursor becomes the resize arrows, to give it one of your sizes, or to center it or move it to a corner or an edge (**Position**). **Edit sizes...** opens the list, `["1280x720", "1920x1080"]`.

## Your applications

Drop shortcuts or scripts in a `shortcuts` folder next to the executable, or list them in `apps.local.json` (updates never touch it; `apps.local.example.json` is a ready-made example), then choose **Reload**:

```json
{
  "apps": [
    { "name": "Notepad", "path": "%windir%\\system32\\notepad.exe" },
    { "name": "My script", "path": "A:/Scripts/thing.ps1", "cwd": "A:/Scripts", "hidden": true }
  ]
}
```

`path` takes a program with its arguments, a file, a folder or an address. `cwd` (starting folder) and `hidden` (no window) are optional. An entry with the same name as a shipped one replaces it.

The hotkey, the text of the search box and the clock are set in `state.json` (`hotkey`, `placeholder_text`, `show_clock`).

## Linux

- On Wayland, bind the executable to a shortcut in your desktop's settings: running it again shows or hides MAGI. The window list stays empty.
- Some tools rely on `xdg-open`, `udisksctl` (Eject), `playerctl` and `pactl` (media keys).
- The Resize Menu isn't available.

## License

Free for personal, non-commercial use: see [LICENSE](../LICENSE). Download it only from the [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), Anthropic's AI, contributed to the code.
