# LCL Converter

**English** · [Français](README.fr.md) · [日本語](README.jp.md) · [中文](README.zh-CN.md)

A batch converter for Windows and Linux, built on ffmpeg.

1. **Add** files, folders, or links (YouTube, Bandcamp, SoundCloud and whatever else yt-dlp reads).
2. **Pick a preset**: YouTube, Instagram, target file size, copy without re-encoding, MP3, Opus, FLAC, WAV, WebP, GIF, Discord emoji and stickers.
3. **Convert**. Results go next to each file, or to the folder you chose, and never overwrite anything. The ffmpeg command is shown live and can be copied.

The rows under the list adjust the preset: definition, frame rate, vertical format, HDR, encoder, quality, logo (still or animated), channels, muffled sound, old radio, loudness, fades, music, cover and file name on the picture.

On Windows, ffmpeg and yt-dlp are downloaded on first use, after asking; ffprobe, optional, installs from the settings. On Linux, install ffmpeg with your package manager. The round button in the title bar opens the settings: theme, tool versions, reset of the presets.

**Edit Tracks** puts the tracks of one or more files together in a new MKV or MP4, without re-encoding, or extracts a single sound or subtitle track in its own format (SRT, FLAC, M4A...): choose and reorder them (drag, or `Alt`+arrows), set their language, title, default and forced flags and delay. The original is kept, unless you choose to replace it once the new file is checked.

## Your own presets

Put them in a JSON file next to the executable, with `presets` in its name (`presets.local.json`): updates never touch it. `presets.json` holds the shipped ones, good examples to start from.

```json
{ "presets": [{ "name": "MP4 H.264", "kind": "video", "extension": "mp4", "video": ["-c:v", "libx264"], "audio": ["-c:a", "aac"], "crf": { "default": 20, "max": 51 } }] }
```

| Key | Content |
|---|---|
| `name`, `kind`, `extension` | Name, `video`, `audio` or `image`, output extension (left out for a copy) |
| `video`, `audio`, `subtitles` | ffmpeg arguments for each stream |
| `filter`, `logo_filter`, `finish` | Filters before the logo, on the logo, and last |
| `crf` | Adjustable quality: `default` and `max` |
| `encoders` | Graphics card encoders: `name`, `video`, `quality` |
| `channels` | Sound choices: `name`, `args` |
| `hdr` | Variant for HDR sources |
| `cover` | `true`: takes a cover picture |
| `target_size` | `true`: aims at the chosen size, in two passes |
| `max_kb`, `attempts` | Size limit of an image, and the settings tried in order |

## License

Free for personal, non-commercial use: see [LICENSE](../LICENSE). Download it only from the [releases](https://github.com/Nyaldee/nyaruhodo/releases). [Claude](https://claude.com), Anthropic's AI, contributed to the code.
