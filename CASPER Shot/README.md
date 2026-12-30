# CASPER Shot

**English** · [Français](README.fr.md) · [日本語](README.jp.md) · [中文](README.zh-CN.md)

A tiny Windows screenshot tool that lives in the tray.

- `PrintScreen` captures the screen under the cursor.
- `Shift+PrintScreen`, or a click on the tray icon, captures a region: drag to select, or click a window. Escape cancels.
- **Pick a Color**, in the tray menu, copies the color of a pixel (`#dd2e44`): a magnifier follows the cursor, the arrow keys move by one pixel.

Each capture is copied to the clipboard and saved as WebP, in a folder per month. A preview shows briefly: click it to open the image, right-click it to open its folder. The tray menu also turns the hotkeys off and starts CASPER Shot with Windows.

## Settings

Tray menu → **Settings** opens `state.json`; **Reload** applies the changes.

| Key | Content |
|---|---|
| `quality` | WebP quality, 0 to 99; 100 is lossless |
| `hotkey_fullscreen`, `hotkey_region` | `Ctrl`, `Alt`, `Shift`, `Win` with a letter, a digit, F1 to F12 or `PrintScreen` |
| `save_path` | Folder of the captures |
| `preview_percent` | Preview size, in % of the screen; 0 for none |
| `preview_duration_ms` | How long the preview stays |

If the tray tooltip says "hotkeys unavailable", a shortcut is misspelled in `state.json`.

## License

Free for personal, non-commercial use: see [LICENSE](../LICENSE). Download it only from the [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), Anthropic's AI, contributed to the code.
