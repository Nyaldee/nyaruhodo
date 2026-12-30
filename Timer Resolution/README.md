# Timer Resolution

**English** · [Français](README.fr.md) · [日本語](README.jp.md) · [中文](README.zh-CN.md)

A Windows service that keeps the system timer at its finest resolution (usually 0.5 ms instead of 15.6 ms), all the time or only while chosen programs run.

Open a terminal **as administrator** in the `Timer Resolution` folder:

```
timer_resolution.exe install     installs the service and starts it
timer_resolution.exe uninstall   stops the service and removes it
timer_resolution.exe status      shows the resolution and the service state
```

- **Windows 11**: restart once after the installation, if `install` says so. It turns on a registry setting without which the resolution wouldn't reach your games.
- **Only for some programs**: list them in `processes.txt`, one per line (`game.exe`). An empty list means all the time. Changes apply right away.
- **Moving the folder**: run `install` again afterwards.
- **Updating**: run `timer_resolution_updater.bat` as administrator. Your `processes.txt` is kept.

## License

Free for personal, non-commercial use: see [LICENSE](../LICENSE). Download it only from the [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), Anthropic's AI, contributed to the code.
