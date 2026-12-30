# MAGI Launcher

<p align="center">
  <img src="MAGI Launcher.png" alt="MAGI Launcher">
</p>

[English](README.md) · [Français](README.fr.md) · **日本語** · [中文](README.zh-CN.md)

Windows と Linux 向けの、キーボードだけで操作するアプリランチャーです。`Ctrl+Space` を押し、数文字入力して Enter を押すだけです。

## できること

入力するとアプリを検索します。ほかにも：

- **計算式**（`2*(3+4)`）や**色**（`#3a8ea0`）：Enter でコピーします。
- **それ以外**：Win+R と同じように実行します。

一覧には MAGI 自身のツールもあります：

| ツール | |
|---|---|
| **ウィンドウ**（`Tab`） | 開いているウィンドウへの切り替え、終了（`Delete`）、強制終了（`Shift+Delete`） |
| **Timer** | `5m`、`90s`、`1h` |
| **Note** | 短いメモ。Enter でコピー |
| **Copy History** | コピーしたテキスト。メモリ内だけに保持し、ディスクには書き込みません |
| **Auto-restart** | 登録したプログラムが終了すると、すぐに再起動 |
| **Auto-kill** | 登録したプログラムが起動すると、すぐに終了。既定では無効で、有効にして 10 秒後に動作開始 |
| **Recycle Bin**（ごみ箱） | 中身の表示、または空にする（`Shift+Enter`） |
| **Eject** | USB ドライブの取り外し |
| **Emoji**、**Theme**、**Font**、メディアキー | |

`Shift+Delete` は強力な操作です。エクスプローラーのウィンドウを強制終了するとタスクバーも一時的に閉じ、強制的な取り外しは書き込み中のファイルを壊すことがあります。

## キー

| キー | 操作 |
|---|---|
| `↑` `↓`、`←` `→` | 1 項目 / 10 項目移動 |
| `Enter` / `Shift+Enter` | 起動 / フォルダーで表示 |
| `Delete` / `Shift+Delete` | ツール内：項目を削除 / すべて削除 |
| `Escape` | 戻る、次に閉じる |
| `Ctrl+1` … `Ctrl+0` | ウィンドウサイズ（画面幅の 10 %～100 %） |
| `Ctrl+-` / `Ctrl+=` | 枠線 |

通知領域アイコンのメニューから、各機能の有効・無効、サインイン時の自動起動（**Launch at Startup**）、終了ができます。

**Resize Menu**（Windows、既定では無効）：ウィンドウの端の、カーソルがサイズ変更の矢印になる場所を右クリックすると、登録したサイズに変更したり、中央・四隅・端に配置したり（**Position**）できます。**Edit sizes...** で一覧 `["1280x720", "1920x1080"]` を開きます。

## アプリの登録

実行ファイルの隣の `shortcuts` フォルダーにショートカットやスクリプトを入れるか、`apps.local.json` に書きます（更新しても変更されません。`apps.local.example.json` が見本です）。その後 **Reload** を選びます：

```json
{
  "apps": [
    { "name": "メモ帳", "path": "%windir%\\system32\\notepad.exe" },
    { "name": "スクリプト", "path": "A:/Scripts/thing.ps1", "cwd": "A:/Scripts", "hidden": true }
  ]
}
```

`path` には、引数付きのプログラム、ファイル、フォルダー、アドレスを指定できます。`cwd`（開始フォルダー）と `hidden`（ウィンドウなし）は省略できます。付属の項目と同じ名前の項目は、それを置き換えます。

ホットキー、検索欄の文字、時計は `state.json`（`hotkey`、`placeholder_text`、`show_clock`）で設定します。

## Linux

- Wayland では、デスクトップの設定で実行ファイルにショートカットを割り当ててください。もう一度実行すると MAGI の表示が切り替わります。ウィンドウ一覧は空のままです。
- 一部のツールは `xdg-open`、`udisksctl`（Eject）、`playerctl` と `pactl`（メディアキー）を使います。
- Resize Menu は使えません。

## ライセンス

個人的かつ非商用の利用に限り無料です。[LICENSE](../LICENSE)（英語）をご覧ください。ダウンロードは[リリース](https://github.com/Nyaldee/nyaruhodo/releases)からのみ行ってください。コードには Anthropic の AI、[Claude](https://claude.com) が貢献しています。
