# Timer Resolution

[English](README.md) · [Français](README.fr.md) · [日本語](README.jp.md) · **中文**

一个 Windows 服务，让系统计时器保持最精细的分辨率（通常为 0.5 毫秒，而不是 15.6 毫秒），可以始终生效，也可以只在指定程序运行时生效。

在 `Timer Resolution` 文件夹中**以管理员身份**打开终端：

```
timer_resolution.exe install     安装并启动服务
timer_resolution.exe uninstall   停止并移除服务
timer_resolution.exe status      显示分辨率和服务状态
```

- **Windows 11**：如果 `install` 有提示，安装后请重启一次。它会启用一项注册表设置，否则该分辨率不会对游戏生效。
- **仅限部分程序**：在 `processes.txt` 中每行写一个（`game.exe`）。列表为空表示始终生效。更改立即应用。
- **移动文件夹后**：请重新运行 `install`。
- **更新**：以管理员身份运行 `timer_resolution_updater.bat`，`processes.txt` 会保留。

## 许可证

仅限个人非商业用途免费使用，见 [LICENSE](../LICENSE)（英文）。请只从 [releases](https://github.com/Nyaldee/nyaruhodo/releases) 下载。Anthropic 的 AI [Claude](https://claude.com) 参与了代码编写。
