# CASPER View

**English** · [Français](README.fr.md) · [日本語](README.jp.md) · [中文](README.zh-CN.md)

An image and comic viewer for Windows and Linux. It reads folders and comic archives without extracting them and remembers where you stopped.

- **Images**: JPEG, PNG, WebP, GIF, JPEG XL, SVG, BMP, TIFF, TGA, PSD, QOI, DDS, ICO, HDR, OpenEXR, PNM.
- **Archives**: zip/cbz, 7z/cb7, rar/cbr, tar/cbt.
- **Open** by dropping an image, a folder or an archive on the window. At the end of a volume, one more page opens the next one.
- **Read** one or two pages at a time, left to right or right to left, or as a continuous strip (webtoons).
- **Auto mode** turns the pages by itself.

| Key | Action |
|---|---|
| ← → or A, D | Previous / next page in the reading direction (Shift: a single page) |
| ↑ ↓ or W, S | 10 pages forward / back |
| Home / End | First / last page |
| Wheel, + − | Zoom |
| 0 / 1 | Fit to the window / actual size |
| Z | Magnifier that follows the mouse |
| T / L / C | Two pages / reading direction / continuous scrolling |
| R / Shift+R | Rotate |
| O / B / G | Open a folder / files of the folder / pages |
| H / Ctrl+R | History / reopen the last one |
| E | Show in the folder |
| P | Auto mode |
| Ctrl+S | Export the view as WebP |
| Delete / Shift+Delete | Move to the Recycle Bin / delete for good: the image, or the whole archive after a confirmation |
| F or F11 | Fullscreen |
| Ctrl+, | Settings |

Gamepad: D-pad or left stick to turn pages, right stick to move the image, LB/RB zoom, A fit, B auto mode, X rotate, Y settings, Start history, Back fullscreen.

**Settings** (round button in the title bar): all of the above, plus page buttons at the sides of the image for the mouse, speed of auto mode, history, opening images with CASPER View, Windows right-click menu, color theme, and hardware acceleration (smoother, about 100 MB more memory). They're saved in `state.json`, next to the executable.

## License

Free for personal, non-commercial use: see [LICENSE](../LICENSE). Download it only from the [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), Anthropic's AI, contributed to the code.
