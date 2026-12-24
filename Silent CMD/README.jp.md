# Silent CMD

[English](README.md) · [Français](README.fr.md) · **日本語** · [中文](README.zh-CN.md)

Windows でコマンドやスクリプトをコンソールウィンドウなしで実行します。ショートカットやタスク スケジューラから使えます。

```
silent_cmd.exe [オプション] <コマンド> [引数...]
```

| オプション | 効果 |
|---|---|
| `--delay <秒>` | 実行前に待機します |
| `--dir <パス>` | このフォルダーで実行します |
| `--log <ファイル>` | 出力をこのファイルに書き込みます（毎回上書き） |
| `--nowait` | 終了を待ちません |

```
silent_cmd.exe --delay 5 --dir "C:\Work" --log out.log myscript.bat arg1 arg2
```

終了コードはコマンドのものです。起動できない場合は `1`、オプションが不完全な場合は `2` です。

`.bat` をダブルクリックすると、必ず一瞬コンソールが表示されます。代わりに、スクリプトを引数にした `silent_cmd.exe` へのショートカットを作成してください。

## ライセンス

個人的かつ非商用の利用に限り無料です。[LICENSE](../LICENSE)（英語）をご覧ください。ダウンロードは[リリース](https://github.com/Nyaldee/nyaruhodo/releases)からのみ行ってください。コードには Anthropic の AI、[Claude](https://claude.com) が貢献しています。
