# LCL Patcher

[English](README.md) · [Français](README.fr.md) · [日本語](README.jp.md) · **中文**

适用于 Windows 和 Linux 的双向补丁工具。`.lps` 补丁能把原始文件变成修改后的文件，也能再变回来。文件大小不限。

- **Apply Patch**：选择补丁，再选择文件。如果文件已打过补丁，会询问是否还原。
- **Create Patch**：选择原始文件和修改后的文件，然后保存补丁。
- **Scramble File**：保存一份无法读取的文件副本，以及修复它的补丁。
- **Verify Patch**：显示补丁所需文件的大小和 SHA-256。
- **Cut File**：按所选大小切分文件（`movie.iso.001`、`.002`…）。只是原样切分，7-Zip 也能合并。
- **Join Pieces**：选择任意一个分卷，程序会找到其余分卷，并在似乎缺少分卷时提醒。
- **Resize File**：选择文件，再输入大小：可让文件恰好达到该大小、从开头或末尾切掉这么多，或补上这么多零。也能去掉末尾的 00 或 FF 填充。结果另存为新文件。

也可以把文件拖到按钮上：把补丁和文件一起拖到 **Apply Patch**，把原始文件拖到 **Create Patch**。

每个结果都会先校验再替换文件，失败时原文件保持不变。校验只能防止出错，不能防止恶意篡改：请只使用来源可信的补丁。

**设置**（标题栏的圆形按钮）：双击打开 `.lps`、在结果旁写入 `.log`、配色主题。

## 命令行

```
lcl_patcher apply <patch.lps> <文件> [--force] [--log]
lcl_patcher restore <patch.lps> <文件> [--log]
lcl_patcher create <原始文件> <修改后的文件> <patch.lps> [--log]
lcl_patcher scramble <文件> <副本> <patch.lps> [--log]
lcl_patcher verify <patch.lps>
lcl_patcher cut <文件> <大小，例如 700MB>
lcl_patcher join <分卷> <合并后的文件> [--force]
lcl_patcher resize <文件> [<大小> | +<大小> | -<大小> | trim] [--cut-start <大小>] [--output <文件>]
```

不加 `--output` 时，`resize` 直接修改文件；文件不存在则创建。`+` 补零，`-` 切掉末尾，`trim` 去掉填充。不写大小则显示当前大小。

`--force` 会对补丁无法识别的文件强制打补丁，或合并看起来不完整的分卷。退出码：`0` 成功，`1` 失败，`2` 命令格式错误。在 Windows 的交互式 `cmd` 中，请使用 `start /wait /b lcl_patcher …`。

## 许可证

仅限个人非商业用途免费使用，见 [LICENSE](../LICENSE)（英文）。请只从 [releases](https://github.com/Nyaldee/nyaruhodo/releases) 下载。Anthropic 的 AI [Claude](https://claude.com) 参与了代码编写。
