# ffmpeg-skill

**コーディング AI に、動画編集ソフトを。** Claude Code、Cursor、Codex など
`SKILL.md` を読むエージェントと MCP クライアントが、手元の FFmpeg で映像・音声を
編集し、できたファイルを自分で確かめます。クラウド不要、API キー不要、
Python の標準ライブラリだけです。

[ウェブサイト](https://kajisho5.github.io/ffmpeg-skill/?lang=ja) ·
[使い方の例](docs/use-cases/README.md)（英語） ·
[デモ](docs/demos.md) ·
[npm](https://www.npmjs.com/package/ffmpeg-skill) ·
[English](README.md)

このファイルは日本語の短い案内です。正確な仕様は英語版 [README.md](README.md)
が正で、開発者向けの「Development」の節は英語版だけにあります。長い説明は
末尾の Detail Files にあります。エージェントが毎回読む手順は
[SKILL.md](SKILL.md)、全ツールのフラグは [references/scripts.md](references/scripts.md)、
機械が読める契約の説明は [docs/contract.md](docs/contract.md) です。
何がインストールされ何に触れるかは
[SECURITY.md](SECURITY.md#what-you-install-and-what-it-touches) を見てください。

使い方の例（頼み方から確認まで、英語）:
[字幕つきの縦型ショート](docs/use-cases/vertical-short.md) ·
[ポッドキャストをオーディオグラムに](docs/use-cases/audiogram.md) ·
[スマホの動画を整える](docs/use-cases/phone-clip.md) ·
[長い収録を短く詰める](docs/use-cases/cut-down.md) ·
[1 本のマスターを各プラットフォームへ](docs/use-cases/platforms.md) ·
[2 台のカメラで撮った講演](docs/use-cases/two-cameras.md)

## 何をするものか

エージェントに決まった手順（調べる → できるだけ劣化なしで編集する → 検査する
→ 確かめる）を教え、実際の作業を `ffmpeg` / `ffprobe` で行う **41 個のツール**
を同梱しています。カット、結合、無音の削除、尺と縦横比の調整、字幕と
カラオケ、重ね合わせとモーショングラフィックス、HDR → SDR と LUT、音声の
クリーンアップと型つきのダイナミクス処理、ズレ補正つきの同期、マルチカム、
ラウドネス、納品チェック、編集全体をプロジェクトとして書き出す処理、
フォルダの一括処理です。`ffmpeg` と `python3` が PATH にあれば、オフラインで、
アップロードしたくない映像にも使えます。

守る決まりは次のとおりです。

- **まず実際のファイルを見る。** どの作業も `probe.py` から始め、ファイル名では
  なく測った長さ、fps（可変フレームレートの検出つき）、解像度、回転、
  ビット深度、Dolby Vision を含む HDR の形式、色のタグ、すべての音声
  ストリームから判断します。
- **元のファイルを守る。** 入力として宣言したファイルと同じ出力先は拒否し、
  既存の出力を置き換えるには `--overwrite` が必要です。出力の既定名は
  `<input>_<operation>.<ext>` です（`batch --watch` のジョブだけ、前回届けた
  ファイルが変わっていなければ置き換えることがあります）。
- **型のあるツールを呼ぶ。** `--aspect 9:16` や `--fit pad` のような名前つき
  オプションを渡し、FFmpeg のコマンドとフィルターグラフはツールが組み立てます。
  呼び出し側のフィルターグラフ、`-vf` 文字列、そのほかの ffmpeg オプションは
  受け付けません。必要なオプションが無ければ、スキルの外で FFmpeg を直接
  動かすか、型のあるフラグとして足す issue を開いてください。
- **できるだけ劣化なしで。** `cut.py` と `loudness.py` は触る必要のないものを
  ストリームコピーします。再エンコードは、フレーム単位で正確なカット、
  フィルター、形式の変更、許容範囲より遠いキーフレームのときだけです。
- **書き出す前に計画し、書いたあとに確かめる。** どのツールも `--dry-run`、
  `--plan FILE`（あとで `render.py FILE` が実行し、入力が変わっていれば断る）、
  `--json`、`--fast`、`--progress`、`--timeout`、`--overwrite` を受け取ります。
  出力を調べ直し、映像が変わったときは `look.py` のコンタクトシートを見ます。
  報告は `Done:` か `Failed:` のどちらかで、一部だけの結果は `Done:` に
  足りない部分を `Notes:` で書きます。
- **決めるのは呼び出し側。** このリポジトリは「手」で、ファイルを切り、測り、
  書き出し、構造化された JSON を返します。どこを切るか、納品物を承認して
  よいか、どの場面が見どころか、字幕に何と書くかは決めません。字幕の文は
  書かれたとおりに焼き込み、収まるように書き換えません。顔・商品・被写体の
  検出や追跡、場面の「面白さ」の判定もありません。`look.py` は PNG を描くだけで、
  見るのは呼び出したエージェント自身の視覚です。

単体では手元で動く FFmpeg のエンジンで、ほかに何もいりません。
[kajisho5](https://github.com/kajisho5) のエコシステムの中では、計画や承認を
担う上位のスキルがこのツールを呼び、こちらから呼ぶことはありません。
依存は一方向です。対応表は詳細ファイルにあります。

## クイックスタート

```bash
npx ffmpeg-skill setup
```

`setup` は、このマシンで見つかったすべてのエージェントにスキルを入れ
（`~/.claude`、`~/.cursor`、`~/.codex` または `~/.agents`。どれも無ければ
Claude Code）、`ffmpeg` が動かなければ FFmpeg を入れ（`brew install
ffmpeg-full`、`winget install --id Gyan.FFmpeg -e` または
`sudo apt-get install -y ffmpeg`。実行する前に表示し、`--no-ffmpeg` なら
パッケージマネージャーは一切動かしません）、最後に `doctor` を実行して
その終了コードを返します。Node 16 以上と Python 3.10 以上が必要で、
どちらもインストールはしません。

1 つずつ行うなら:

```bash
sudo apt install ffmpeg        # FFmpeg 本体（Ubuntu/Debian の例）
npx ffmpeg-skill               # Claude Code へ（Cursor: --cursor、Codex: --codex、全部: --all）
npx ffmpeg-skill doctor        # ffmpeg、ffprobe、必要な部品を点検
npx ffmpeg-skill contract --json | head -40   # 機械が読める契約
```

インストール済みのコピーは自動では更新されません。もう一度実行すると
新しくなります。更新方法はインストール経路ごとに詳細ファイルにあります。

`doctor` 全体の `ok` とツールごとの `usable` は別の合図です。`ok` は、
どれかのツールが必要とするものが 1 つでも無ければ false になります
（`subtitles` の無い素の Homebrew の `ffmpeg` など）。「このマシンで
`caption.py` を動かせるか」は `doctor --json` の `tools` を見てください。

あとはエージェントに話しかけます。「`interview.mp4` の 0:45–1:20 と
5:00–5:25 を残して、60 秒のリールにして」と頼むと、エージェントは
`probe.py`、`cut.py --accurate`、`fit.py --aspect 9:16 --fit crop`、
`export.py --preset reels`、`check.py --platform reels`、`look.py` を実行し、
見たコンタクトシートとともに実際の長さ・サイズ・fps・音声を報告します。

ツールは単独でも使えます。

```bash
S=~/.claude/skills/ffmpeg-skill/scripts
python3 $S/probe.py input.mp4 --compact
python3 $S/fit.py input.mp4 --duration 60 --method trim --aspect 9:16 --dry-run
python3 $S/export.py input.mp4 --preset reels --json
```

Windows の Git Bash では、Python を Microsoft Store から入れた場合にだけ
`python3` が PATH にあります。python.org から入れた場合は `python`
（または `py` ランチャー）に置き換えてください。インストーラーと
`doctor` / `contract` はこれを自動で扱います。

プラットフォームへの納品は 1 コマンドです。

```bash
python3 $S/render.py talk.mp4 --template tiktok --cues cues.txt
```

テンプレートは `tiktok`、`reels`、`shorts`、`youtube-shorts`、`youtube`、
`x`、`linkedin`、`facebook`、`podcast`、`audiogram` があります。クロップ、
プラットフォームの UI を避けた字幕、ラウドネス、書き出しプリセット、
書き出したファイルへの検査まで行います。`--template all` は 7 つの動画の
届け先を書き出し、表を `<name>_pack.md` に書きます。別名も使えます
（`youtube-shorts` = `shorts`、`ig` = `reels`、`twitter` = `x`、`fb` = `facebook`）。

編集のあとにはレビューページも作れます。エージェントに頼むか、
`npx ffmpeg-skill review project.json --result run.json` を実行すると、
素材・手順と検査・セーフエリアを重ねた仕上がり・タイムラインを並べた
ローカルの HTML が 1 つできます。直したい箇所を選んで書くとエージェントへの
指示文ができ、何もアップロードされません。英語、日本語、韓国語、中国語に
対応しています。

## ツール

41 個すべて Python 3.10 以上の標準ライブラリだけで書かれ、`--help`、
`--dry-run`、`--json`、`--plan FILE` を持ち、失敗すると 0 以外で終わって
stderr に理由を書きます。`--json-brief` は同じ結果を約 3 分の 1 のバイト数で
出します。`export.py`、`render.py`、`batch.py` 以外の再エンコードするツールは
`--codec h264|hevc|av1|prores`、`--quality N`、`--hw` / `--no-hw` を受け取ります。

- **分析と確認**: `probe`、`scenes`（シーンの切れ目、ビート、見どころ候補は
  測った代わりの指標で並べるだけ）、`look`
- **編集**: `cut`、`fit`、`silence`、`join`、`cropdetect`、`deinterlace`、
  `denoise`、`redact`、`sphere`、`straighten`、`insert`、`background`、
  `reverse`、`stabilize`、`sequence`、`waveform`、`freeze`、`pad`、
  `speedramp`、`loop`、`broll`、`metadata`、`grid`
- **音声**: `audio`、`loudness`、`sync`
- **映像**: `caption`、`graphics`、`overlay`、`color`
- **納品**: `export`、`check`、`proxy`、`report`
- **まとめて動かす**: `render`、`batch`、`multicam`、`verify`

ツールではないものの面の一部として、`mcp/server.py`（MCP の通信路）と
`scripts/_contract.py`（`contract --json`、`doctor`）があります。
各ツールの正確な仕様は詳細ファイルと [references/scripts.md](references/scripts.md)
にあります。

音声も一人前の入力です。WAV、FLAC、MP3、M4A/AAC、OGG、Opus、MKA は動画と
同じコマンドで `probe`、`cut`、`join`、`silence`、`loudness`、`audio`、
`sync`、`check --platform podcast` を通ります。動画の入力に音声の拡張子を
付けると音声だけを取り出します。映像のツールは音声ファイルを
「input has no video stream」で断ります。

音声からの字幕（`caption.py --transcribe`）とフィラー削除
（`silence.py --transcribe --filler`）には、別に入れる手元の音声認識
エンジンが 1 つ必要です。いちばん簡単なのは `pip install faster-whisper`
です。初回の実行でモデルをダウンロードすることがあり、音声はマシンの外に
出ません。エンジンが無ければ推測せず、インストール方法を示して断ります。
手元の文字起こしを渡すこともできます。エンジンが無くてもほかはすべて動きます。

## エージェントのために作られている

**SPEC**（Self-Producing Execution Contract）: 各ツールの `input_schema` は、
コードの横で手書きせず、CLI を定義している `argparse` パーサーから実行時に
作られます。契約、SKILL.md、MCP のツール定義、ドキュメントがずれると
CI が失敗します。`contract --json` は 41 個のツール（と `fit --rect` の別名
`crop`）について、入力・出力スキーマ、役割、必要な FFmpeg の機能、
ドライラン対応、検証方法、安定性（コア 12 個が `stable`、残り 29 個が
`beta`）などを記述します。`mutates_input` は常に `false` です。

MCP サーバーは自分のツール表を持たず、`tools/list` を契約から作ります。
ふだんはコアの 12 個（`render`、`look`、`caption`、`export`、`check`、
`fit`、`cut`、`audio`、`loudness`、`graphics`、`silence`、`probe`）だけを
示し、`FFMPEG_SKILL_MCP_FULL=1` で 41 個すべてを示します。どちらでも
すべてのツールが `tools/call` で名前を指定して呼べます。
`FFMPEG_SKILL_ROOTS` を付けると、名指ししたディレクトリの外の入力・出力を
断ります。設定例、進み具合の通知、プロンプトレシピは詳細ファイルにあります。

`doctor` は `ffmpeg -encoders / -decoders / -filters / -bsfs` を読み、必要な
部品がこのビルドにあるかを作業前に報告します。読めない一覧は `missing`
ではなく `unknown` になります。フォント（文字体系ごと）、GPU エンコーダーの
有無、FFmpeg の既知の CVE との照合（確認日つきの同梱表、助言のみ）も
報告します。ローカルの使用記録は既定で無効で、`FFMPEG_SKILL_USAGE_LOG` を
付けたときだけ、パスや引数の値を含まない行を手元に足します。

## 注意点

- **可変フレームレート**（スマホや画面の録画）は `probe.py` が見つけ、
  再エンコードするツールは一定のレートにそろえます。コピーのカットは
  キーフレームに寄るので、寄りが 0.5 秒を超えると再エンコードします。
  フレーム単位で正確に切るなら `cut.py --accurate`、H.264 なら全体を
  再エンコードしない `cut.py --smart` があります。
- **HDR は HDR のまま**残します。H.264 の納品や LUT の前に、意図して
  `color.py --to-sdr` で変換してください（`zscale` が必要で、素の Homebrew
  の `ffmpeg` にはありません）。`--peak` は素材のマスタリングの明るさに
  合わせます。トーンマッピングは判断なので、フレームを見て確かめます。
- **ラウドネス**は YouTube と SNS に −14 LUFS / −1 dBTP（既定）、
  ポッドキャストに `-I -16 --tp -1.5`、放送に `-I -23`。−40 LUFS 以下と
  測ったクリップは部屋の音で、上げるとノイズが上がります。
- **フレームの変更が先、文字はあと。** 組み直してから字幕です。16:9 を
  9:16 にクロップすると幅の 70 % を捨てるので、決める前にコンタクトシートを
  見て、`--crop-x` / `--crop-y` かぼかしパッドを選んでください。
  顔や被写体の自動追跡はありません。
- **字幕**は文を書き換えず、句を意識して折り返し、収まらなければ
  `--fit-size` で小さくします。ラテン文字以外は文字体系でフォントを選び、
  描けるフォントが無いマシンでは豆腐の四角ではなく失敗します。
  焼き込まれた字幕やロゴは、位置が固定した矩形なら `redact.py --mode delogo`
  で周りから埋められますが、インペインティングではなく、動くものは対象外です。
- **無音が見つからない**ときは、既定のしきい値 −35 dBFS に対してツールが
  出すヒント（いちばん静かな区間から求めた `--threshold`）を使い、切る前に
  `--list` で間を確かめてください。フィラーは測った単語の時刻があるときだけ
  取り除きます。ビートに合わせたカットも、測れる拍が無ければ断ります。
- **アルファ**は頼んだときだけ残ります。再エンコードは既定で不透明な
  H.264 を書き、アルファを失った結果は確認済みになりません
  （`--keep-alpha` / `--drop-alpha`）。
- **GPU エンコード**は明示したときだけです（Apple Silicon の VideoToolbox、
  macOS 以外の NVENC は SDR のみ）。`libx264` / `libx265` の無い LGPL ビルド
  だけ例外で、VideoToolbox を自動で使い、結果にそう書きます。QSV、VAAPI、
  AMF は `doctor` が報告するだけで、使うツールはありません。
- **`verified` は測れることだけ**を対象にします。絵の内容、被写体の収まり、
  字幕の読みやすさ、色の見た目、ミックスのバランス、リップシンクは
  `unverified` に並ぶので、`look.py` で見て、聞いて確かめてください。
  読めなかった値は合格ではなく `not_measured` の失敗です。
- **長いマスターには長い `--timeout` を。** 既定は ffmpeg の呼び出し 1 回
  あたり 1800 秒で、1 時間の 1080p を全部再エンコードすると超えることが
  あります。`--timeout 0` か大きな値、または `--fast` を渡してください。
  長い連鎖は手でつながず、`render.py` のプロジェクトにしてください。

## 互換性と動作環境

- FFmpeg 6.1 以上（3.0.0 で 5.x をやめ、古いビルドは断ります。CI は
  6.1 / 7.1 / 8 / 9 をテストしています）
- Python 3.10 以上、標準ライブラリだけ（3.0.0 で 3.9 をやめました）
- Node 16 以上は `npx` のインストーラーにだけ必要です

少なくとも 1 つのツールが必要とする部品（`libx264`、`aac`、`drawtext`、
`subtitles`、`loudnorm`、`xfade` など。`stabilize.py` だけ `libvidstab`）が
すべてあるかどうかは `doctor` が言います。apt と gyan.dev のビルドには
すべて入り、Homebrew のボトルには `libass` / `libfreetype` / `libzimg` の
無いものがあります。macOS では `brew install ffmpeg-full` が keg-only
なので、PATH の扱いに注意してください。素の `ffmpeg` が PATH にある場合、
スキルは同じ Homebrew の場所の `ffmpeg-full` を自分で使います。詳細は
詳細ファイルにあります。

実機の映像でのテスト結果（コーパス、同期、無音、シーン検出、エージェント
評価、1 時間の収録の実測）は詳細ファイルにあります。数字は Linux
（書いてあるところでは macOS）で測ったもので、すべての OS・ファイル種別への
主張ではありません。

## インストールと安定性

入手経路は npm（`npx ffmpeg-skill`）、Claude Code / Codex のプラグイン、
Gemini CLI の拡張機能、MCP サーバー（`npx -y ffmpeg-skill mcp`）、
MCP Registry、GitHub のリリースです。経路ごとのコマンド、Node なしの手作業
コピー、更新と取り除き、インストールしたコピーの調べ方は詳細ファイルに
あります。手でコピーする場合は `SKILL.md`、`package.json`、`LICENSE`、
`scripts/`、`templates/`、`mcp/`、`references/` と `docs/contract.md` を
コピーし、`docs/` の残り（デモの GIF）はコピーしません。

4.x では、コアの 12 個のツール名、CLI の引数、JSON の出力のキー、終了コードを
5.0 まで保ちます。残りの 29 個は、1 マイナーの予告のあとマイナーリリースで
引数や出力のキーを変えることがあります。`main` ではなくタグの付いた
バージョンに固定してください。変更は [CHANGELOG.md](CHANGELOG.md) にあります。

## ドキュメント

| | |
|---|---|
| [docs/use-cases/](docs/use-cases/README.md) | 6 つの依頼を最初から最後まで（英語） |
| [README.md](README.md) | 英語版（Development の節を含む）。食い違えばこちらが正 |
| [SKILL.md](SKILL.md) | エージェントが読む手順、依頼 → ツールの対応、報告の形、落とし穴 |
| [references/scripts.md](references/scripts.md) | 全ツールのフラグごとの説明と判定のしきい値 |
| [docs/contract.md](docs/contract.md) | 契約のフィールド、MCP との関係、安定性の約束 |
| [examples/README.md](examples/README.md) | 自然な言葉の依頼とその裏のコマンド |
| [docs/design-decisions.md](docs/design-decisions.md) | 不具合に見えて実は判断である動き。不具合を報告する前に読む |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 範囲、開発環境、テスト、プルリクエストに求めること |
| [SECURITY.md](SECURITY.md) / [PRIVACY.md](PRIVACY.md) | 非公開の報告方法、使用記録 |
| [CHANGELOG.md](CHANGELOG.md) | リリースごとの変更 |

支援は [GitHub Sponsors](https://github.com/sponsors/kajisho5) で。issue や
プルリクエストも同じくらい歓迎します。

## ライセンス

[MIT](LICENSE)。ffmpeg-skill はお使いの FFmpeg のビルドを別の実行ファイル
として動かし、FFmpeg には FFmpeg のライセンスがあります。libx264、libx265、
libvidstab のような GPL の部品を含むビルドは GPL の条件に従います。
`doctor` は選んだ実行ファイルが報告するライセンスを表示します。
[FFmpeg のライセンスと配布についての情報](https://ffmpeg.org/legal.html)

## Detail Files

必要なものだけ `muse.read` で開いてください。

- [README.ja.detail-overview.md](README.ja.detail-overview.md) — レビューページ、エコシステムの対応表、なぜこの設計か、論文、クイックスタートの全手順、プラットフォーム納品、設計の原則 10 項目。導入や設計の理由を正確に知りたいときに開く。
- [README.ja.detail-tools.md](README.ja.detail-tools.md) — 41 ツール全部の表（分析・編集・音声・映像・納品・オーケストレーション）と、音声を一人前の入力として扱う規則。どのツールが何をするか、フラグの意味を確かめるときに開く。
- [README.ja.detail-agents.md](README.ja.detail-agents.md) — SPEC、契約のフィールド、MCP の設定と大きさ、doctor の機能・フォント・GPU・CVE・使用記録の詳細。エージェントや MCP クライアントに組み込むときに開く。
- [README.ja.detail-gotchas.md](README.ja.detail-gotchas.md) — VFR、キーフレーム、HDR、字幕の折り返しと大きさ、ビート、フィラー、絵文字、文字体系のフォント、診断の出し方など注意点の全文。編集が思いどおりにならないときに開く。
- [README.ja.detail-faq.md](README.ja.detail-faq.md) — 生の ffmpeg を渡せない理由、41 ツールの理由、`verified` の範囲、縦型クロップ、ベトナム語字幕、カラオケ、HDR → SDR、Remotion との違い、ドライランと計画、焼き込み字幕、追跡なし、GPU。限界を正確に知りたいときに開く。
- [README.ja.detail-compat-testing.md](README.ja.detail-compat-testing.md) — FFmpeg バージョン互換とパーサーの履歴、実機コーパスとベンチマークの数字、字幕納品テスト、1 時間の収録の実測、長い編集の計画。数字の根拠が要るときに開く。
- [README.ja.detail-install.md](README.ja.detail-install.md) — 入手経路ごとのインストール、macOS の `ffmpeg-full`、更新・取り除き、インストールしたコピーの調べ方、動作環境、安定性の約束と破壊的変更の履歴、ドキュメント一覧。入れる・直す・固定するときに開く。
