# MELCHIOR Editor

[English](README.md) · [Français](README.fr.md) · **日本語** · [中文](README.zh-CN.md)

Windows と Linux 向けの軽量なテキストエディターです。終了時に確認はありません。保存の有無にかかわらず、すべてのタブが次回の起動時に戻ります。

- **タブ**、2 ファイルの並列表示、フォルダーのサイドバー、ミニマップ。
- 主要言語の**構文ハイライト**、マルチカーソル、括弧の自動補完、JSON の整形とエラー検出。
- 正規表現に対応した**検索と置換**。ファイル内でもフォルダー全体でも使えます。
- **文字コードと改行コード**はそのまま保持され、変更もできます。
- **大きなファイル**でも軽快です。

| キー | 操作 |
|---|---|
| Ctrl+N / Ctrl+O / Ctrl+S | 新規 / 開く / 保存 |
| Ctrl+W / Ctrl+Shift+T | タブを閉じる / 最後のタブを開き直す |
| Ctrl+Tab | 次のタブ |
| Ctrl+\\ / Ctrl+B | 分割表示 / サイドバー |
| Ctrl+P / Ctrl+R / Ctrl+G | ファイルへ移動 / 最近のファイル / 行へ移動 |
| Ctrl+F / Ctrl+H / Ctrl+Shift+F | 検索 / 置換 / フォルダー内を検索 |
| Ctrl+D / Alt+F3 | 次の一致を選択 / すべて選択 |
| Alt+↑ ↓ / Shift+Alt+↑ ↓ | 行を移動 / コピー |
| Ctrl+Shift+K / Ctrl+/ | 行を削除 / コメント化 |
| Shift+Alt+F | JSON を整形 |
| Ctrl+ホイール | 文字サイズ |
| F11 | 全画面 |
| Ctrl+, | 設定 |

**設定**（タイトルバーの丸いボタン）：折り返し、ミニマップ、サイドバー、フォント、100 以上のテーマ、文字コード、テキストを MELCHIOR Editor で開く、Windows の右クリックメニュー、ハードウェアアクセラレーション。設定は `state.json`、タブは `session.json` として実行ファイルの隣に保存されます。

絵文字：Google の [Noto Color Emoji](https://github.com/googlefonts/noto-emoji)（SIL Open Font License 1.1）。

## ライセンス

個人的かつ非商用の利用に限り無料です。[LICENSE](../LICENSE)（英語）をご覧ください。ダウンロードは[リリース](https://github.com/Nyaldee/nyaruhodo/releases)からのみ行ってください。コードには Anthropic の AI、[Claude](https://claude.com) が貢献しています。
