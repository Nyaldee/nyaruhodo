# LCL Patcher

**English** · [Français](README.fr.md) · [日本語](README.jp.md) · [中文](README.zh-CN.md)

A two-way patcher for Windows and Linux. An `.lps` patch turns the original file into the modified one, and back again. Files can be any size.

- **Apply Patch**: pick a patch, then the file. If the file is already patched, it offers to restore the original.
- **Create Patch**: pick the original and the modified file, then save the patch.
- **Scramble File**: saves an unreadable copy of a file, and the patch that repairs it.
- **Verify Patch**: shows the size and SHA-256 of the files a patch expects.
- **Cut File**: cuts a file into pieces of the size you choose (`movie.iso.001`, `.002`…). They're raw slices: 7-Zip can join them too.
- **Join Pieces**: pick any piece, it finds the others and warns if one seems to be missing.
- **Resize File**: pick a file, then type a size: make it exactly that size, cut that much from its start or end, or add zeros. It can also cut the 00 or FF padding at the end. The result is a new file.

Files can also be dropped on the buttons: the patch and its file together on **Apply Patch**, the original on **Create Patch**.

Every result is checked before it replaces your file, so a failure leaves it untouched. A patch protects against mistakes, not against malice: only apply those from sources you trust.

**Settings** (round button in the title bar): open `.lps` files by double-click, write a `.log` next to each result, color theme.

## Command line

```
lcl_patcher apply <patch.lps> <file> [--force] [--log]
lcl_patcher restore <patch.lps> <file> [--log]
lcl_patcher create <original> <modified> <patch.lps> [--log]
lcl_patcher scramble <file> <scrambled> <patch.lps> [--log]
lcl_patcher verify <patch.lps>
lcl_patcher cut <file> <size, such as 700MB>
lcl_patcher join <piece> <joined file> [--force]
lcl_patcher resize <file> [<size> | +<size> | -<size> | trim] [--cut-start <size>] [--output <file>]
```

`resize` changes the file in place without `--output`, and creates it if it doesn't exist. `+` adds zeros, `-` cuts the end, `trim` cuts the padding. With no size, it shows the current one.

`--force` patches a file the patch doesn't recognize, or joins pieces that look incomplete. Exit code: `0` success, `1` failure, `2` malformed command. In an interactive Windows `cmd`, use `start /wait /b lcl_patcher …`.

## License

Free for personal, non-commercial use: see [LICENSE](../LICENSE). Download it only from the [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), Anthropic's AI, contributed to the code.
