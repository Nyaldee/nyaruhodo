# LCL Patcher

[English](README.md) · [Français](README.fr.md) · **日本語** · [中文](README.zh-CN.md)

Windows と Linux 向けの双方向パッチャーです。`.lps` パッチは元のファイルを変更後のファイルに変え、逆に元へ戻すこともできます。ファイルサイズに制限はありません。

- **Apply Patch**：パッチ、次にファイルを選びます。すでにパッチ済みなら、元に戻すかどうかを尋ねます。
- **Create Patch**：元のファイルと変更後のファイルを選び、パッチを保存します。
- **Scramble File**：読めない状態にしたコピーと、それを修復するパッチを保存します。
- **Verify Patch**：パッチが想定するファイルのサイズと SHA-256 を表示します。
- **Cut File**：ファイルを指定したサイズに分割します（`movie.iso.001`、`.002`…）。何も加えない単純な分割なので、7-Zip でも結合できます。
- **Join Pieces**：分割ファイルを 1 つ選ぶと残りを見つけて結合し、足りないようなら知らせます。
- **Resize File**：ファイルを選んでサイズを入力すると、ちょうどそのサイズにする、先頭または末尾からその分を切り取る、ゼロを追加する、のいずれかを選べます。末尾の 00 や FF の埋め草も取り除けます。結果は新しいファイルになります。

ファイルはボタンにドロップすることもできます。**Apply Patch** にはパッチとファイルを一緒に、**Create Patch** には元のファイルをドロップします。

結果は必ず検証してからファイルを置き換えるため、失敗しても元のファイルはそのままです。パッチの検証は間違いを防ぐもので、悪意は防げません。信頼できる入手元のパッチだけを適用してください。

**設定**（タイトルバーの丸いボタン）：`.lps` をダブルクリックで開く、結果の隣に `.log` を書き出す、カラーテーマ。

## コマンドライン

```
lcl_patcher apply <patch.lps> <ファイル> [--force] [--log]
lcl_patcher restore <patch.lps> <ファイル> [--log]
lcl_patcher create <元のファイル> <変更後のファイル> <patch.lps> [--log]
lcl_patcher scramble <ファイル> <コピー> <patch.lps> [--log]
lcl_patcher verify <patch.lps>
lcl_patcher cut <ファイル> <サイズ（例：700MB）>
lcl_patcher join <分割ファイル> <結合後のファイル> [--force]
lcl_patcher resize <ファイル> [<サイズ> | +<サイズ> | -<サイズ> | trim] [--cut-start <サイズ>] [--output <ファイル>]
```

`--output` がなければ `resize` はファイルを直接変更し、存在しなければ作成します。`+` はゼロを追加、`-` は末尾を切り取り、`trim` は埋め草を取り除きます。サイズを省略すると現在のサイズを表示します。

`--force` は、パッチが認識しないファイルにも適用し、不完全に見える分割ファイルも結合します。終了コード：`0` 成功、`1` 失敗、`2` コマンドの誤り。Windows の対話的な `cmd` では `start /wait /b lcl_patcher …` を使ってください。

## ライセンス

個人的かつ非商用の利用に限り無料です。[LICENSE](../LICENSE)（英語）をご覧ください。ダウンロードは[リリース](https://github.com/Nyaldee/nyaruhodo/releases)からのみ行ってください。コードには Anthropic の AI、[Claude](https://claude.com) が貢献しています。
