# LCL Converter

[English](README.md) · [Français](README.fr.md) · **日本語** · [中文](README.zh-CN.md)

ffmpeg を使った、Windows と Linux 向けの一括変換ツールです。

1. ファイル、フォルダー、リンクを**追加**します（YouTube、Bandcamp、SoundCloud など、yt-dlp が読めるもの）。
2. **プリセットを選びます**：YouTube、Instagram、目標ファイルサイズ、再エンコードなしのコピー、MP3、Opus、FLAC、WAV、WebP、GIF、Discord の絵文字とスタンプ。
3. **変換**します。結果は各ファイルの隣か、選んだフォルダーに保存され、上書きはしません。ffmpeg のコマンドはリアルタイムで表示され、コピーできます。

一覧の下の項目でプリセットを調整できます：解像度、フレームレート、縦長、HDR、エンコーダー、品質、ロゴ（静止画・アニメーション）、チャンネル、こもった音、古いラジオ、音量、フェード、音楽、カバー画像、映像上のファイル名。

Windows では、ffmpeg と yt-dlp を初回使用時に確認のうえダウンロードします。ffprobe（任意）は設定からインストールできます。Linux では、ffmpeg をパッケージマネージャーでインストールしてください。タイトルバーの丸いボタンで設定を開きます：テーマ、ツールのバージョン、プリセットの初期化。

**Edit Tracks** は、1 つまたは複数のファイルのトラックを、再エンコードせずに新しい MKV または MP4 にまとめます。音声または字幕を 1 つだけ選ぶと、元の形式（SRT、FLAC、M4A など）で取り出します。トラックの選択と並べ替え（ドラッグ、または `Alt`+矢印キー）、言語、タイトル、既定・強制フラグ、遅延の設定ができます。元のファイルは残りますが、新しいファイルの確認後に置き換えることも選べます。

## 自分のプリセット

実行ファイルの隣に、名前に `presets` を含む JSON ファイル（`presets.local.json`）を置きます。更新しても変更されません。付属の `presets.json` が参考になります。

```json
{ "presets": [{ "name": "MP4 H.264", "kind": "video", "extension": "mp4", "video": ["-c:v", "libx264"], "audio": ["-c:a", "aac"], "crf": { "default": 20, "max": 51 } }] }
```

| キー | 内容 |
|---|---|
| `name`、`kind`、`extension` | 名前、`video`・`audio`・`image`、出力の拡張子（コピーの場合は省略） |
| `video`、`audio`、`subtitles` | 各ストリームの ffmpeg 引数 |
| `filter`、`logo_filter`、`finish` | ロゴの前、ロゴ自体、最後にかけるフィルター |
| `crf` | 調整できる品質：`default` と `max` |
| `encoders` | GPU エンコーダー：`name`、`video`、`quality` |
| `channels` | 音声の選択肢：`name`、`args` |
| `hdr` | HDR ソース用の設定 |
| `cover` | `true`：カバー画像を付ける |
| `target_size` | `true`：選んだサイズに 2 パスで合わせる |
| `max_kb`、`attempts` | 画像の最大サイズと、順に試す設定 |

## ライセンス

個人的かつ非商用の利用に限り無料です。[LICENSE](../LICENSE)（英語）をご覧ください。ダウンロードは[リリース](https://github.com/Nyaldee/nyaruhodo/releases)からのみ行ってください。コードには Anthropic の AI、[Claude](https://claude.com) が貢献しています。
