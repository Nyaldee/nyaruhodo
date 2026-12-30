# BALTHASAR Index

**English** · [Français](README.fr.md) · [日本語](README.jp.md) · [中文](README.zh-CN.md)

Finds files and folders by name on Windows, as you type, across millions of files.

At first launch, choose how your disks are read:

- **With a service**: straight from the MFT, the table where each NTFS disk lists all its files. Windows asks for permission once. The service only runs while it reads.
- **As administrator**: the same, with nothing installed, but Windows asks at each launch.
- **Folder by folder**: no permission needed, but slower, and some system folders stay closed.

Reading the disks never writes to them. The index is kept in `index.db`, next to the executable. While the app is open, it follows changes live. The first two ways also catch up with those made while it was closed; otherwise, press `F5`. Before deleting the app, choose another way than the service: that removes it.

NTFS disks, USB sticks included, are added when plugged in; as administrator, press `F5`. Turn on the others (FAT32, exFAT) in the settings: they are always read folder by folder.

## Search

| Type | To find |
|---|---|
| `holiday 2024` | Names with both words, accents and case ignored |
| `projects\report` | This text in the full path; `projects\` alone gives everything in such folders |
| `ext:mkv;mp4` | Files with these extensions |
| `>1gb`, `<500kb` | Files above or below a size |
| `!word` | Names without this word |
| `"two words"`, `mkv \| mp4` | This exact text; one or the other |
| `*.mkv` | The whole name: `*` stands for anything, `?` for one character |
| `video:`, `audio:`, `image:`, `doc:`, `zip:`, `exe:` | Files of this kind |
| `file:`, `folder:`, `empty:` | Only files, only folders, folders with nothing in the index: also those left out or closed to the app |
| `dm:today`, `dm:lastweek`, `dm:2026-12`, `dm:>2025` | What was modified then: `today`, `yesterday`, `this` or `last` with `week`, `month` or `year`, or a date |

## Keys

| Key | Action |
|---|---|
| `Enter`, `Ctrl+Enter` | Open, show in folder |
| `Ctrl`+click, `Shift`+click, `Ctrl+A`, drag from outside a name | Select several results |
| `Ctrl+C`, `Ctrl+X`, `Ctrl+V` | Copy, cut and paste files, with File Explorer too |
| Drag a name | Take the files to a folder in the list, or to any app that accepts them |
| `Ctrl+Shift+C` | Copy the path |
| `F2` | Rename |
| `Del`, `Shift+Del` | Move to the Recycle Bin, delete permanently |
| `F5`, `Ctrl+R` | Read the disks again |
| `Ctrl+,` | Settings |

`Del` and `Ctrl+A`, `C`, `X`, `V` act on the files once you've clicked in the list or used the arrow keys; while you type, they act on the text. Right-click a result for the same actions, and click a column title to sort.

**Settings** (round button in the title bar): disks and folders to leave out, how to read them, launch at startup, color theme.

Closing the window, or `Esc` on an empty search, keeps the app in the **tray**, ready to search. Click its icon to bring it back; right-click it to see what was modified today, update the index, open the settings or exit. Launched at startup, it stays in the tray.

## License

Free for personal, non-commercial use: see [LICENSE](../LICENSE). Download it only from the [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), Anthropic's AI, contributed to the code.
