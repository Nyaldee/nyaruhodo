# MAGI Launcher

<p align="center">
  <img src="MAGI Launcher.png" alt="MAGI Launcher">
</p>

[English](README.md) · [Français](README.fr.md) · [日本語](README.jp.md) · **中文**

适用于 Windows 和 Linux 的纯键盘应用启动器：按 `Ctrl+Space`，输入几个字母，按 Enter。

## 功能

输入即可搜索应用，也可以输入：

- **算式**（`2*(3+4)`）或**颜色**（`#3a8ea0`）：按 Enter 复制；
- **其他内容**：像 Win+R 一样运行。

列表中还有 MAGI 自带的工具：

| 工具 | |
|---|---|
| **窗口**（`Tab`） | 切换到已打开的窗口，关闭（`Delete`）或强制结束（`Shift+Delete`） |
| **Timer** | `5m`、`90s`、`1h` |
| **Note** | 快速便笺，按 Enter 复制 |
| **Copy History** | 复制过的文本，只保存在内存中，从不写入磁盘 |
| **Auto-restart** | 所列程序一关闭就重新启动 |
| **Auto-kill** | 所列程序一运行就关闭。默认关闭；启用 10 秒后开始生效 |
| **Recycle Bin**（回收站） | 浏览内容，或清空（`Shift+Enter`） |
| **Eject** | 弹出 USB 驱动器 |
| **Emoji**、**Theme**、**Font**、媒体键 | |

`Shift+Delete` 是强力操作：强制结束文件资源管理器窗口会让任务栏短暂消失，强制弹出可能损坏正在写入的文件。

## 按键

| 按键 | 操作 |
|---|---|
| `↑` `↓`、`←` `→` | 移动一项 / 十项 |
| `Enter` / `Shift+Enter` | 启动 / 在文件夹中显示 |
| `Delete` / `Shift+Delete` | 在工具中：删除该项 / 全部删除 |
| `Escape` | 返回，然后关闭 |
| `Ctrl+1` … `Ctrl+0` | 窗口大小，屏幕宽度的 10 % 到 100 % |
| `Ctrl+-` / `Ctrl+=` | 边框 |

通知区域图标的菜单可以开关各项功能、让 MAGI 随登录启动（**Launch at Startup**）以及退出。

**Resize Menu**（Windows，默认关闭）：在任意窗口边缘、光标变成调整大小箭头的地方点击右键，即可应用你预设的尺寸，或将窗口居中、移到角落或边缘（**Position**）。**Edit sizes...** 打开尺寸列表 `["1280x720", "1920x1080"]`。

## 你的应用

把快捷方式或脚本放进可执行文件旁的 `shortcuts` 文件夹，或写入 `apps.local.json`（更新时不会改动；`apps.local.example.json` 是现成的示例），然后选择 **Reload**：

```json
{
  "apps": [
    { "name": "记事本", "path": "%windir%\\system32\\notepad.exe" },
    { "name": "我的脚本", "path": "A:/Scripts/thing.ps1", "cwd": "A:/Scripts", "hidden": true }
  ]
}
```

`path` 可以是带参数的程序、文件、文件夹或地址。`cwd`（起始文件夹）和 `hidden`（不显示窗口）可省略。与自带条目同名的条目会替换它。

快捷键、搜索框文字和时钟在 `state.json` 中设置（`hotkey`、`placeholder_text`、`show_clock`）。

## Linux

- 在 Wayland 上，请在桌面设置中为可执行文件绑定快捷键：再次运行会显示或隐藏 MAGI。窗口列表保持为空。
- 部分工具依赖 `xdg-open`、`udisksctl`（Eject）、`playerctl` 和 `pactl`（媒体键）。
- Resize Menu 不可用。

## 许可证

仅限个人非商业用途免费使用，见 [LICENSE](../LICENSE)（英文）。请只从 [releases](https://github.com/Nyaldee/nyaruhodo/releases) 下载。Anthropic 的 AI [Claude](https://claude.com) 参与了代码编写。
