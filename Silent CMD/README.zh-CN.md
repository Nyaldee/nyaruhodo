# Silent CMD

[English](README.md) · [Français](README.fr.md) · [日本語](README.jp.md) · **中文**

在 Windows 上运行命令或脚本而不显示控制台窗口，可用于快捷方式或任务计划程序。

```
silent_cmd.exe [选项] <命令> [参数...]
```

| 选项 | 作用 |
|---|---|
| `--delay <秒>` | 运行命令前等待 |
| `--dir <路径>` | 在此文件夹中运行 |
| `--log <文件>` | 将输出写入此文件，每次覆盖 |
| `--nowait` | 不等待命令结束 |

```
silent_cmd.exe --delay 5 --dir "C:\Work" --log out.log myscript.bat arg1 arg2
```

退出码即命令自身的退出码；无法启动时为 `1`，选项不完整时为 `2`。

双击 `.bat` 总会闪现控制台：请改为创建指向 `silent_cmd.exe` 的快捷方式，并把脚本作为参数。

## 许可证

仅限个人非商业用途免费使用，见 [LICENSE](../LICENSE)（英文）。请只从 [releases](https://github.com/Nyaldee/nyaruhodo/releases) 下载。Anthropic 的 AI [Claude](https://claude.com) 参与了代码编写。
