# Timer Resolution

[English](README.md) · [Français](README.fr.md) · **日本語** · [中文](README.zh-CN.md)

システムタイマーを最も細かい分解能（通常は 15.6 ms ではなく 0.5 ms）に保つ Windows サービスです。常時、または選んだプログラムの実行中だけ動作します。

`Timer Resolution` フォルダーで、ターミナルを**管理者として**開きます：

```
timer_resolution.exe install     サービスをインストールして開始
timer_resolution.exe uninstall   サービスを停止して削除
timer_resolution.exe status      分解能とサービスの状態を表示
```

- **Windows 11**：`install` が求めた場合は、インストール後に一度再起動してください。分解能をゲームにも反映させるためのレジストリ設定を有効にします。
- **特定のプログラムだけ**：`processes.txt` に 1 行に 1 つずつ書きます（`game.exe`）。空の場合は常時動作します。変更はすぐに反映されます。
- **フォルダーを移動した場合**：もう一度 `install` を実行してください。
- **更新**：`timer_resolution_updater.bat` を管理者として実行します。`processes.txt` は保持されます。

## ライセンス

個人的かつ非商用の利用に限り無料です。[LICENSE](../LICENSE)（英語）をご覧ください。ダウンロードは[リリース](https://github.com/Nyaldee/nyaruhodo/releases)からのみ行ってください。コードには Anthropic の AI、[Claude](https://claude.com) が貢献しています。
