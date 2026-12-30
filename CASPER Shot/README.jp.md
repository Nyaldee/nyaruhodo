# CASPER Shot

[English](README.md) · [Français](README.fr.md) · **日本語** · [中文](README.zh-CN.md)

通知領域に常駐する、Windows 向けの小さなスクリーンショットツールです。

- `PrintScreen`：カーソルのある画面をキャプチャします。
- `Shift+PrintScreen`、または通知領域アイコンのクリック：範囲をキャプチャします。ドラッグで選ぶか、ウィンドウをクリックします。Escape で取り消します。
- 通知領域メニューの **Pick a Color**：ピクセルの色（`#dd2e44`）をコピーします。拡大鏡がカーソルを追い、矢印キーで 1 ピクセルずつ動きます。

キャプチャはクリップボードにコピーされ、月ごとのフォルダーに WebP で保存されます。短時間表示されるプレビューは、クリックで画像を、右クリックでフォルダーを開きます。アイコンのメニューから、ホットキーの無効化や Windows 起動時の自動実行もできます。

## 設定

アイコンのメニュー → **Settings** で `state.json` を開き、**Reload** で変更を反映します。

| キー | 内容 |
|---|---|
| `quality` | WebP の品質。0～99、100 は可逆圧縮 |
| `hotkey_fullscreen`、`hotkey_region` | `Ctrl`、`Alt`、`Shift`、`Win` と、文字・数字・F1～F12・`PrintScreen` の組み合わせ |
| `save_path` | 保存先フォルダー |
| `preview_percent` | プレビューの大きさ（画面に対する %）。0 で非表示 |
| `preview_duration_ms` | プレビューの表示時間 |

アイコンのツールチップに「hotkeys unavailable」と表示される場合は、`state.json` のショートカットの書き方が誤っています。

## ライセンス

個人的かつ非商用の利用に限り無料です。[LICENSE](../LICENSE)（英語）をご覧ください。ダウンロードは[リリース](https://github.com/Nyaldee/nyaruhodo/releases)からのみ行ってください。コードには Anthropic の AI、[Claude](https://claude.com) が貢献しています。
