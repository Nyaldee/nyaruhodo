# CASPER Shot

[English](README.md) · [Français](README.fr.md) · [日本語](README.jp.md) · **中文**

常驻通知区域的小巧 Windows 截图工具。

- `PrintScreen`：截取光标所在的屏幕。
- `Shift+PrintScreen` 或点击通知区域图标：截取区域。拖动选择，或点击某个窗口；按 Escape 取消。
- 图标菜单中的 **Pick a Color**：复制某个像素的颜色（`#dd2e44`）。放大镜跟随光标，方向键每次移动一个像素。

每张截图都会复制到剪贴板，并以 WebP 格式保存到按月划分的文件夹。预览会短暂显示：点击打开图片，右键点击打开所在文件夹。图标菜单还可以关闭快捷键，或让 CASPER Shot 随 Windows 启动。

## 设置

图标菜单 → **Settings** 打开 `state.json`，**Reload** 应用更改。

| 键 | 内容 |
|---|---|
| `quality` | WebP 质量，0 到 99；100 为无损 |
| `hotkey_fullscreen`、`hotkey_region` | `Ctrl`、`Alt`、`Shift`、`Win` 加字母、数字、F1 到 F12 或 `PrintScreen` |
| `save_path` | 截图文件夹 |
| `preview_percent` | 预览大小，占屏幕的百分比；0 为不显示 |
| `preview_duration_ms` | 预览显示时长 |

如果图标提示显示“hotkeys unavailable”，说明 `state.json` 中有快捷键写错了。

## 许可证

仅限个人非商业用途免费使用，见 [LICENSE](../LICENSE)（英文）。请只从 [releases](https://github.com/Nyaldee/nyaruhodo/releases) 下载。Anthropic 的 AI [Claude](https://claude.com) 参与了代码编写。
