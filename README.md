# MemCleanM

必要なアプリのために、バックグラウンドアプリのRAM常駐量を整理するWindows向けツールです。アプリごとのメモリ使用量を確認し、用途別プリセットと保護設定で整理対象を管理できます。

## ダウンロード

現在の配布版は **v0.3.3（プレビュー版）** です。

- [MemCleanM-v0.3.3.zip](https://github.com/mezon-web/MemCleanM-Releases/releases/download/v0.3.3/MemCleanM-v0.3.3.zip)
- [SHA-256確認用ファイル](https://github.com/mezon-web/MemCleanM-Releases/releases/download/v0.3.3/MemCleanM-v0.3.3.zip.sha256.txt)
- [画面付きHTMLマニュアル](https://github.com/mezon-web/MemCleanM-Releases/releases/download/v0.3.3/MemCleanM-v0.3.3-Manual-ja.html)（ダウンロードしてブラウザーで開く）
- [更新内容](https://github.com/mezon-web/MemCleanM-Releases/releases/tag/v0.3.3) · [変更履歴](CHANGELOG.md) · [過去のリリース](https://github.com/mezon-web/MemCleanM-Releases/releases)

Windows 11 x64で検証しています。Windows 10 x64は実機未検証です。.NETは同梱していません。[.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/ja-jp/download/dotnet/10.0)を別途インストールしてください。アプリは管理者権限なしで実行できます。

ZIPを展開し、`MemCleanM-v0.3.3` フォルダ内の `MemCleanM.exe`を起動してください。ZIPにはアプリと`使い方.html`が入っています。このリポジトリは案内・配布専用です。GitHubが自動表示する「Source code」のZIP/tar.gzはこの案内リポジトリの内容で、アプリ本体やアプリのソースコードではありません。

## 画面イメージ

**整理するアプリの選択**　アプリごとのメモリ使用量や保護状態を確認しながら、整理する対象を選べます。アプリ名や数値は架空の例です。

![メモリの使用状況と、整理対象を選ぶチェックボックスが並ぶアプリ一覧](images/overview.png)

**用途別のプリセット**　「ゲーム前」など、よく使うアプリの組み合わせを登録しておけます。

![「ゲーム前」の整理候補にブラウザーと音楽プレーヤーを登録した例](images/profiles.png)

## 使い方

1. ZIPを展開して`MemCleanM-v0.3.3` フォルダ内の`MemCleanM.exe`を起動します。
2. しばらく使わないアプリの左端にチェックを入れます。
3. 左下の選択件数で対象を確認し、「選択プロセスを整理」を押します。
4. 下部の結果を確認します。詳細は結果のボタン、過去の記録は「実行履歴」へ。

「ゲーム前」「画像生成前」など、よく使う組み合わせはプリセットへ登録できます。作業中のアプリや保護設定に登録したアプリは整理対象から除外します。任意で「自動実行 ON」にすると、メモリ不足と低負荷の条件が続く場合だけ整理します。起動時は必ずOFFです。自動起動・ネットワーク通信は行いません。

画面の見方と操作手順は[画面付きHTMLマニュアル](https://github.com/mezon-web/MemCleanM-Releases/releases/download/v0.3.3/MemCleanM-v0.3.3-Manual-ja.html)を参照してください。画像内蔵の1ファイルで、オフラインでも使えます。最初に基本の4手順を案内し、詳細は折りたたみで確認できます。画面例の拡大・印刷/PDF保存にも対応しています。

## 主な機能

- コンパクトな画面で、ウィンドウを移動・最大化・終了
- 同じアプリの複数プロセスをまとめて表示し、必要ならPIDごとに展開・選択
- 検索・絞り込みを変えても保持する選択、検索外の選択件数表示
- 用途別プリセットと共通／用途別の保護設定、未起動EXEの登録
- RAM常駐量、Private Bytes、CPU使用率、PC全体のメモリ状況の確認
- 整理直後と30秒後の計測、対象別の結果、最大100件の履歴
- 列幅・列順・ウィンドウ位置の保存、検索や選択のショートカット
- CPU・I/O・GPU・音声・最近の使用を考慮する自動選択
- 任意の自動実行、メモリ不足の継続判定、再整理待機、最小化中の継続とOFFによる停止

## 整理で起きること

Windowsの機能で対象プロセスのRAM常駐量を縮小します。アプリを終了したり、データを破棄したりする操作ではありません。必要になったメモリは再び読み込まれるため、次に使うときに遅くなる場合があります。

常駐量の合計には共有ページも含まれます。減少した常駐量と、PC全体で増えた空きメモリは同じとは限りません。メモリリーク・コミット上限・GPUのVRAM不足を解消するものではありません。メモリに余裕がある場合は整理不要です。

## 設定と更新

設定・保護対象・プリセット・実行履歴を起動用EXEの隣の「UserData」に保存します。旧保存先のデータは残りますが、自動移行されず初期状態で始まります。今後の更新時は、終了後に「UserData」を新しいEXEの隣にコピーしてください。 保存先が書き込み不可の場合は起動時に警告して終了します。別の場所には保存しません。 整理を実行する前に、保護するアプリを再登録してください。`--data-dir` で保存先を指定することもできます。

## ファイルの確認

ZIPとSHA-256確認用ファイルを同じフォルダへ保存し、PowerShellで比較してください。

```powershell
Get-FileHash .\MemCleanM-v0.3.3.zip -Algorithm SHA256
Get-Content .\MemCleanM-v0.3.3.zip.sha256.txt
```
