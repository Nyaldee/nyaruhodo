# Silent CMD

**English** · [Français](README.fr.md) · [日本語](README.jp.md) · [中文](README.zh-CN.md)

Runs a command or a script on Windows with no console window, from a shortcut or the Task Scheduler.

```
silent_cmd.exe [options] <command> [args...]
```

| Option | Effect |
|---|---|
| `--delay <seconds>` | Waits before running the command |
| `--dir <path>` | Runs it in this folder |
| `--log <file>` | Writes its output to this file, replaced each time |
| `--nowait` | Doesn't wait for it to finish |

```
silent_cmd.exe --delay 5 --dir "C:\Work" --log out.log myscript.bat arg1 arg2
```

The exit code is the command's own; `1` if it can't be launched, `2` if an option is incomplete.

A `.bat` opened by double-click always flashes a console: create a shortcut to `silent_cmd.exe`, with the script as its argument, instead.

## License

Free for personal, non-commercial use: see [LICENSE](../LICENSE). Download it only from the [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), Anthropic's AI, contributed to the code.
