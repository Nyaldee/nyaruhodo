# LCL Converter

[English](README.md) · [Français](README.fr.md) · [日本語](README.jp.md) · **中文**

基于 ffmpeg 的批量转换工具，适用于 Windows 和 Linux。

1. **添加**文件、文件夹或链接（YouTube、Bandcamp、SoundCloud 以及 yt-dlp 支持的其他网站）。
2. **选择预设**：YouTube、Instagram、目标文件大小、不重新编码的复制、MP3、Opus、FLAC、WAV、WebP、GIF、Discord 表情和贴纸。
3. **转换**。结果保存在每个文件旁边或所选文件夹中，绝不覆盖已有文件。ffmpeg 命令实时显示，可以复制。

列表下方的选项用于调整预设：分辨率、帧率、竖屏、HDR、编码器、质量、徽标（静态或动画）、声道、闷音效果、老式收音机、响度、淡入淡出、音乐、封面以及画面上的文件名。

在 Windows 上，首次使用时会在询问后下载 ffmpeg 和 yt-dlp；可选的 ffprobe 可在设置中安装。在 Linux 上，请用包管理器安装 ffmpeg。标题栏的圆形按钮打开设置：主题、工具版本、重置预设。

**Edit Tracks** 将一个或多个文件的轨道合并为新的 MKV 或 MP4，无需重新编码；只选一条音频或字幕轨道时，则以其自身格式（SRT、FLAC、M4A 等）提取：可选择轨道、调整顺序（拖动，或 `Alt`+方向键），并设置语言、标题、默认和强制标记以及延迟。原文件会保留，也可选择在新文件通过检查后将其替换。

## 自己的预设

把它们放在可执行文件旁、名称包含 `presets` 的 JSON 文件中（`presets.local.json`），更新时不会改动。自带的 `presets.json` 是很好的参考。

```json
{ "presets": [{ "name": "MP4 H.264", "kind": "video", "extension": "mp4", "video": ["-c:v", "libx264"], "audio": ["-c:a", "aac"], "crf": { "default": 20, "max": 51 } }] }
```

| 键 | 内容 |
|---|---|
| `name`、`kind`、`extension` | 名称，`video`、`audio` 或 `image`，输出扩展名（复制时省略） |
| `video`、`audio`、`subtitles` | 各个流的 ffmpeg 参数 |
| `filter`、`logo_filter`、`finish` | 徽标之前、徽标本身和最后的滤镜 |
| `crf` | 可调质量：`default` 和 `max` |
| `encoders` | 显卡编码器：`name`、`video`、`quality` |
| `channels` | 声音选项：`name`、`args` |
| `hdr` | 用于 HDR 源的变体 |
| `cover` | `true`：可添加封面 |
| `target_size` | `true`：以两遍编码达到所选大小 |
| `max_kb`、`attempts` | 图片的大小上限，以及依次尝试的设置 |

## 许可证

仅限个人非商业用途免费使用，见 [LICENSE](../LICENSE)（英文）。请只从 [releases](https://github.com/Nyaldee/nyaruhodo/releases) 下载。Anthropic 的 AI [Claude](https://claude.com) 参与了代码编写。
