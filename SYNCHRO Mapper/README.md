# SYNCHRO Mapper

**English** · [Français](README.fr.md) · [日本語](README.jp.md) · [中文](README.zh-CN.md)

A gamepad, keyboard and mouse tester for Windows and Linux, which also measures report rates and turns a gamepad into a keyboard and mouse.

- **Gamepads**: raw sticks (drift shows as it is), triggers, buttons, battery and rumble. Buttons are named by position, as on an Xbox controller. Gamepads with another layout show numbered buttons and gauges, without rumble on Windows.
- **Keyboard and mouse**: what's held, and the last key, click or wheel turn, while the window has focus.
- **Report rate**: frequency, average interval, jitter and longest gap over the last 2 seconds, while the window has focus. Keep a stick or the mouse moving to measure it. It isn't the input latency, which no software can measure alone.
- **Mapping**: turn it on, then click a button or a stick to give it a key, a click, the wheel or the mouse. A profile can be tied to programs, and is then used only in them. Closing the window keeps the mapping running in the tray. A game that already reads the gamepad gets both, one run as administrator on Windows only responds if SYNCHRO Mapper is too, and some anti-cheats forbid simulated input.

On Windows, `P1` to `P4` give the player order, which follows the order of connection: to make a gamepad player 1, unplug them all and plug it in first.

On Linux, mice and some gamepads can only be measured with read access to `/dev/input` and `/dev/hidraw*` (often the `input` group, or root). Mapping needs write access to `/dev/uinput`, which Steam's udev rules often give already. Under Wayland, profiles tied to programs only recognize those that run through XWayland, as most games do.

## License

Free for personal, non-commercial use: see [LICENSE](../LICENSE). Download it only from the [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), Anthropic's AI, contributed to the code.
