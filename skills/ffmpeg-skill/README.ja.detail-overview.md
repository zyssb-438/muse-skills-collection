# 概要・クイックスタート・設計の原則の詳細

[README.ja.md](README.ja.md) の詳細です。この範囲の正確な仕様・数値・手順が必要なときだけ開いてください。英語版 [README.md](README.md) が正で、こちらと食い違う場合は英語版に従います。

<a id="review-page"></a>

### レビューページ

編集のあと、エージェントにレビューページを頼むか（「レビューページを見せて」）、自分で `npx ffmpeg-skill review project.json --result run.json` を実行します（チェックアウトからなら `python3 scripts/_review.py`）。ローカルの HTML ファイルが 1 つできます。素材、各手順とその検査、プラットフォームのセーフエリアを重ねたスマホ枠の中の仕上がり、タイムラインが並びます。クリップや字幕の番号を押し、直したいことを書くと、エージェントへの指示文ができるので、それをコピーしてエージェントに戻します。何もアップロードされません。ページは英語、日本語、韓国語、中国語に対応しています。

<p align="center">
  <a href="https://kajisho5.github.io/ffmpeg-skill/?lang=ja#review"><img src="site/media/review_ja.png" width="820" alt="レビューページ: 左に素材と作業の手順、中央に素材のフレームとタイムラインつきの縦型の仕上がり、右に選んだ字幕とエージェントへの指示"></a><br>
  <sub>講演を縦型ショートにしたもの（AI 生成の映像）をレビューページで開いたところ。</sub>
</p>

**[すべてのビフォー・アフターのデモと、それぞれの実際のコマンド →](docs/demos.md)**。例: カラオケ風アニメーション字幕 `caption.py --animate pop --karaoke`、16:9 から 9:16 への組み直し `fit.py --aspect 9:16 --fit crop`、無音の削除 `silence.py --threshold -35`、ラウドネス `loudness.py -I -14 --tp -1`。どれも `python3 demos/build.py` で作っているので、すべてのフレームを自分で作り直せます。映像は [demos/footage/](demos/footage/README.md) のもので、Google Veo による AI 生成のクリップ（人物も場所も実在しません）と、スマホで撮った数本です。音は合成したもので、いくつかのデモ（HDR10、パノラマ）は合成した映像を使っています。[ショーケース](https://kajisho5.github.io/ffmpeg-skill/?lang=ja#showcase) の頼むだけで編集した 12 本のクリップ（色、スローモーションと縦型への組み直し、スライドを並べた講演とそこから作った字幕つきショート、間の削除、グリーンバックの合成、水平線の補正、スマホで撮った 3 本）の頼んだ内容と実際のコマンドは [docs/showcase.md](docs/showcase.md) にあります。9 本は Google Veo による AI 生成、3 本はスマホで撮ったものです。

`ffmpeg-skill` は、Claude Code、Cursor、Codex など `SKILL.md` を読むエージェントのための [Agent Skill](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills) です。エージェントに決まった手順（調べる → できるだけ劣化なしで編集する → 検査する → 確かめる）を教え、実際の作業を `ffmpeg` / `ffprobe` で行う **41 個のツール** を同梱しています。カット、結合、無音の削除、尺と縦横比の調整、字幕とカラオケ、重ね合わせとモーショングラフィックス、HDR → SDR と LUT、音声のクリーンアップと型つきのダイナミクス処理、ズレ補正つきの同期、マルチカム、ラウドネス、納品チェック、編集全体をプロジェクトとして書き出す処理、フォルダの一括処理です。どのツールも MCP のツールとして呼べます（クライアントに渡す情報を小さくするため、`tools/list` はふだんコアの 12 個だけを示し、`FFMPEG_SKILL_MCP_FULL=1` で 41 個すべてを示します。どちらでも、すべてのツールが `tools/call` で名前を指定して呼べます）。全体は機械が読める契約で記述されています。

`ffmpeg` と `python3` が PATH にあれば動きます。オフラインで、アップロードしたくない映像にも使えます。

- **元のファイルを守ります。** 入力として宣言したファイルと同じ出力先は拒否します。既存の出力を置き換えるには `--overwrite` が必要です。`batch --watch` のジョブは、前回届けたファイルが変わっていなければ置き換えることがあります。ドライランのコマンドにある `-y` が効くのは、ツールが出力先を確かめたあとだけです。
- **型のあるツールを呼びます。** エージェントは `--aspect 9:16` や `--fit pad` のような名前つきのオプションを渡します。FFmpeg のコマンドとフィルターグラフはツールが組み立てます。
- **編集を確かめます。** ツールは素材と書き出したファイルの両方を調べるので、エージェントは成功を報告する前に、実際の長さ、フレームサイズ、音声を確かめられます。

> **SPEC**（Self-Producing Execution Contract）: 各ツールの `input_schema`、つまり契約と MCP の
> ツール定義のうち CLI のフラグと 1 対 1 で一致していなければならない部分は、コードの横で手書きしません。
> CLI をすでに定義している `argparse` のパーサーから実行時に作られ、少しでもずれると CI が失敗します。
> → [詳しい説明](README.ja.detail-agents.md#what-is-spec)

---

<a id="standalone-and-in-an-ecosystem"></a>

## 単体で、そしてエコシステムの中で

**単体では**、手元で動く FFmpeg のエンジンです。調べる → 編集する → 確かめる、`npx ffmpeg-skill` だけで、ほかには何もいりません。API キーもアカウントも、ほかのリポジトリも不要です。単体で使う場合は、この節の残りを読まなくても何も変わりません。

**[kajisho5](https://github.com/kajisho5) の動画制作エコシステムの中では**、このリポジトリは「手」です。ファイルを切り、測り、書き出し、結果を構造化された JSON で返します。どこを切るか、納品物を承認してよいか、どの場面が見どころか、字幕に何と書くかは決めません（利用者の字幕の文は書かれたとおりに焼き込み、収まるように書き換えることはしません）。それはこのエンジンの前にいる「頭脳」の仕事で、エンジンの中にはありません。

| やりたいこと | 使うもの |
|---|---|
| ファイルを今すぐ切る、つなぐ、測る、書き出す | **このリポジトリ**（`ffmpeg-skill`）、単体で |
| カット点を決める、納品物を承認する、編集全体を計画する | [`video-production-agent`](https://github.com/kajisho5/video-production-agent) / [`AI-video-production-OS`](https://github.com/kajisho5/AI-video-production-OS) |
| 生の `ffmpeg` を書かずに、ワークスペース全体で型のある編集グラフを組む | [`video-editing-skill`](https://github.com/kajisho5/video-editing-skill) / [`audio-production-skill`](https://github.com/kajisho5/audio-production-skill) |
| 実際の収録に Remotion のモーショングラフィックス（アニメーション字幕、無音のジャンプカット、音のピークに合わせた動き）を載せる | [`remotion-ffmpeg-skill`](https://github.com/kajisho5/remotion-ffmpeg-skill): そのコンポジションは、長さ、fps、フレーム、無音、シーンの切れ目、音のピーク、ビートをこのリポジトリの `probe.py`、`silence.py`、`scenes.py` から受け取ります。レンダリング結果を `check.py` と `look.py` で確かめ、グラフィックスのレイヤーを `overlay.py` で合成し（`--sparse` モードでは `--place`）、`render.py --template` で書き出します |

エコシステムのほかのリポジトリ（[`media-analysis-skill`](https://github.com/kajisho5/media-analysis-skill)、[`transcription-skill`](https://github.com/kajisho5/transcription-skill)、[`subtitle-skill`](https://github.com/kajisho5/subtitle-skill)、[`thumbnail-skill`](https://github.com/kajisho5/thumbnail-skill)、[`color-grading-skill`](https://github.com/kajisho5/color-grading-skill)、[`motion-graphics-skill`](https://github.com/kajisho5/motion-graphics-skill)、[`qc-skill`](https://github.com/kajisho5/qc-skill)）は、どのエージェントフレームワークとも同じように、このリポジトリの `contract --json`、各ツールの `--json` 出力、`doctor` を読みます。このリポジトリからそれらを呼ぶことはありません。依存は一方向です。

---

<a id="why"></a>

## なぜ

「FFmpeg を知っている」エージェントでも推測はします。フレームレートを決めつけ、コンテナに入らないコーデックを選び、ストリームコピーで済むファイルを再エンコードし、結果を開かずに「できました」と報告します。このスキルは推測をなくします。

- **まず実際のファイルを見る。** どの作業も `probe.py` から始めます。エージェントはファイル名ではなく、測った長さ、fps、解像度、色、音声のレイアウトから判断します。
- **シェルの文字列ではなく、構造化されたツール。** どの操作も型のある引数を持つスクリプトです。シェルを通るものはなく、呼び出し側からフィルターグラフは受け取りません。
- **エージェントが読める契約。** `contract --json` は、ツールごとに、何を受け取り、何を書き出し、どの FFmpeg の部品が必要で、結果をどう確かめるかを記述します。MCP の面はそこから作られます。
- **実行のあとに確かめる。** 結果を調べ、出す先の仕様と照らし合わせ、映像が変わったときはコンタクトシートとして目で見ます。
- **ローカルが基本。** クラウドも API キーも Python の依存パッケージもありません。音声認識エンジン（Parakeet か whisper）が入っていれば、手元での文字起こしを使いますが、必須ではありません。使うのは `caption.py --transcribe` と、1.17 からの `silence.py --transcribe`（`--filler` と一緒に、または 3.6 から `--sentence-min-silence` / `--sentence-margin-tail` と一緒に）です。どちらも手元の文字起こしを代わりに受け取れ、エンジンが無ければ推測せずにインストール方法を示して断ります。どちらも `--engine` と `--model` を受け取り、`FFMPEG_SKILL_ASR_ENGINE` と `FFMPEG_SKILL_ASR_MODEL` でこのマシンの既定を決められます（たとえば whisper.cpp のそのモデルが入っていれば `large-v3-turbo`。どちらも無ければ auto と `base`）。エンジンはこのマシンで動き、音声はアップロードされません。parakeet-mlx、faster-whisper、openai-whisper は初回の実行時にモデルの重みをダウンロードします（parakeet-mlx の既定は Hugging Face から）。

<a id="paper"></a>

## 論文

このスキルの背後にある設計の規律、つまり AI エージェントのための操作ごとの検証は、ポジションペーパーにまとめてあります。論文は ffmpeg-skill 自身を、論文が定義する規律に部分的にしか適合していないと評価しています。

Kajiyama, S. (2026). *What Is Verification-Driven Coding? — A Discipline for Not Trusting Generation.* Zenodo. https://doi.org/10.5281/zenodo.23720216

<a id="quick-start"></a>

## クイックスタート

下の手順 0 から 2 は、1 つのコマンドでできます。`npx ffmpeg-skill setup` は、このマシンで見つかったすべてのエージェントにスキルを入れ（`~/.claude`、`~/.cursor`、`~/.codex` または `~/.agents`。どれも無ければ Claude Code）、`ffmpeg` が動かなければ FFmpeg を入れ（`brew install ffmpeg-full`、`winget install --id Gyan.FFmpeg -e` または `sudo apt-get install -y ffmpeg`。実行する前に表示します。`--no-ffmpeg` ならパッケージマネージャーは一切動かしません）、最後に `doctor` を実行してその終了コードを返します。この 3 つのパッケージマネージャーのどれも無いシステムでは、スキルを入れ、FFmpeg がまだ無いと伝え、0 以外で終わります。Node 16 以上と Python 3.10 以上が必要で、どちらもインストールはしません。

```bash
npx ffmpeg-skill setup
```

同じ手順を 1 つずつ行うと:

```bash
# 0. FFmpeg 本体を一度だけ（Ubuntu/Debian の例。macOS と Windows はインストールの詳細に）
sudo apt install ffmpeg

# 1. Claude Code にスキルを入れる（Cursor: --cursor、Codex: --codex、3 つすべて: --all）
npx ffmpeg-skill

# 2. マシンを点検する: ffmpeg、ffprobe、ツールが必要とする FFmpeg のすべての部品
npx ffmpeg-skill doctor

# 3. （エージェントフレームワーク向け）機械が読める契約を読む
npx ffmpeg-skill contract --json | head -40
```

音声からの字幕（`caption.py --transcribe`）には、別に入れる音声認識エンジンが 1 つ必要です。いちばん簡単なのは `pip install faster-whisper` です。初回の実行でモデルをダウンロードし、音声はマシンの外に出ません。エンジンが無くてもほかはすべて動き、`doctor` はエンジンを「無くてもよいが無い」ものとして示し、`--transcribe` は対応する各エンジンのインストール方法を示して断ります。

インストール済みなら、`npx ffmpeg-skill` をもう一度実行すると `~/.claude/skills/ffmpeg-skill` が新しくなります。コピーは自動では更新されません。

`doctor` 全体の `ok` と、ツールごとの `usable` は別の合図です。`ok` は、*どれかの* ツールが必要とするものが 1 つでも無ければ false になります。つまり、フィルターが 1 つ無いだけで（`subtitles` の無い素の Homebrew の `ffmpeg`、libvidstab の無いビルドなど）、ほとんどのツールは動くのに false になります。ツールごとの答えは `ok` だけでなく `doctor --json` の `tools` を見てください。

あとはエージェントに話しかけます。

> 「`interview.mp4` の 0:45–1:20 と 5:00–5:25 を残して、60 秒のリールにして」

エージェントは `probe.py`、`cut.py --segments 0:45-1:20,5:00-5:25 --accurate`、`fit.py --aspect 9:16 --fit crop`、`export.py --preset reels`、`check.py --platform reels`、`look.py` を実行し、見たコンタクトシートとともに「final.mp4: 60.00 秒、1080×1920、30 fps、AAC ステレオ」と報告します。

<a id="deliver-to-a-platform"></a>

### プラットフォームへ届ける

届け先ごとに 1 つのコマンドで、アプリ自身の UI も考えに入れます。

```bash
python3 $S/render.py talk.mp4 --template tiktok --cues cues.txt
```

これは同梱の `templates/tiktok.json` を埋めます。9:16 のクロップ、TikTok の説明欄より *上* で、いいねの列にかからない位置に 1 語ずつ出る字幕、−14 LUFS、`tiktok` の書き出しプリセット、書き出したファイルへの `check.py --platform tiktok` です。字幕の大きさは納品の表から来るので、1.17.1 からは埋めたプロジェクトに `"fit_size": "on"` も書かれます。誰も指定していない大きさなら、文を 2 つの字幕に分けるのではなく、字幕に収まるまで小さくします。テンプレートが自分の `fit_size` を書いている場合と、`--brand` が字幕の大きさを書いている場合はそちらが優先され、`"fit_size": "off"` のプロジェクトは 1.17.0 と同じ字幕を描きます。テンプレートは `tiktok`、`reels`、`shorts`、`youtube-shorts`、`youtube`、`x`、`linkedin`、`facebook`、`podcast`、`audiogram` の分があります。`--template all`（またはカンマ区切りのリスト）は、同じ編集から 7 つの動画の届け先（`tiktok`、`reels`、`shorts`、`youtube`、`x`、`linkedin`、`facebook`）を書き出し、それぞれ何ができたかの表を `<name>_pack.md` に書きます。`-o` で指定しなければファイルは入力の隣にでき、`--dry-run` は結果の代わりに予定しているすべてのコマンドを示します。`render.py --list-templates` は、テンプレートをフレーム、制限、セーフゾーンとともに表示します。プラットフォーム名を書くところではどこでも別名が使えます（`youtube-shorts` = `shorts`、`ig` = `reels`、`twitter` = `x`、`fb` = `facebook`）。

ツールは単独でも、どのシェルからでも使えます。

```bash
S=~/.claude/skills/ffmpeg-skill/scripts
python3 $S/probe.py input.mp4 --compact
python3 $S/fit.py input.mp4 --duration 60 --method trim --aspect 9:16 --dry-run    # 尺の切り詰めと縦型化を計画する
python3 $S/export.py input.mp4 --preset reels --json                 # 出力を調べた結果つきの構造化された結果
```

Windows の Git Bash では、Python を Microsoft Store から入れた場合にだけ `python3` が PATH にあります。python.org から入れた場合は `python`（または `py` ランチャー）です。「command not found」と出たら、上の `python3` を `python` に置き換えてください。`bin/install.js` と `doctor`/`contract` はこれを自動で扱うので、手で書く必要があるのは上のスクリプトの例だけです。

ほかの頼み方とその裏のコマンド: [examples/README.md](examples/README.md)。生成した映像ですべてを通しで動かすには `npm run demo`（[docs/demos.md](docs/demos.md) のギャラリー）。頼み方から確認までを 1 件ずつ追った例: [docs/use-cases/](docs/use-cases/README.md)（英語）。

<a id="how-it-works"></a>

## しくみ

エージェントは `SKILL.md` を読み、型のある FFmpeg ツールを実行し、構造化された結果を確認します。MCP アダプターは独自のツール表を持たず、契約から同じツールを公開します。[実行と MCP の構成図](references/architecture.ja.md)を参照してください。

<a id="design-principles"></a>

## 設計の原則

スキルのファイルがエージェントに与え、コードが守らせる決まりです。

1. **まず調べる。** ファイル名から判断するツールはありません。何かを切る前に、`probe.py` が長さ、fps（可変フレームレートの検出つき）、解像度、回転、ビット深度、Dolby Vision を含む HDR の形式、色のタグ、すべての音声ストリームを測ります。
2. **できるだけ劣化なしで。** `cut.py` と `loudness.py` は、触る必要のないものをストリームコピーします（`join.py` はクロスフェードと、合わないクリップをそろえるために再エンコードします。`--copy --transition none` は、すでに合っているクリップをストリームコピーでつなぎます）。再エンコードは必要なときだけです。フレーム単位で正確なカット、フィルター、形式の変更、許容範囲より遠いキーフレーム。
3. **書き出す前に計画する。** どのツールも `--dry-run`（ffmpeg のコマンドを表示し、何も書かない。`verify` は無視します）、`--plan FILE`（ドライランを、入力の指紋つきの計画として保存し、あとで `render.py FILE` が実行する。入力が変わっていれば断る。`render` と `verify` は受け付けません）、`--json`（出力を調べた結果つきの構造化された結果）、`--fast`（プレビュー品質）、`--progress`（進み具合と残り時間）、`--timeout`（止まった ffmpeg を終了させて報告し、いつまでも待たない。Ctrl-C や SIGTERM も同じく実行中の ffmpeg を止め、途中までの出力を消し、`kind: interrupted` を報告します）、`--overwrite`（既存の出力を置き換える前の明示的な同意）を受け取ります。あるテストは、契約がドライランで ffmpeg を動かさないとしているすべてのツール（`ffmpeg_execution: none` と、測定のフラグを付けない `cut` と `metadata`）を、偽の ffmpeg の後ろで `--dry-run` で動かし、ffmpeg が呼ばれず、ファイルもできなかったことを確かめます。別のテストは、契約が `--dry-run` に対応するとしているすべてのツール（`verify` 以外）を、デコードのたびに記録する ffmpeg の後ろで動かし、ファイルができなかったこと、デコードしたツールがすべて契約で `analysis_only` とされているものだったことを確かめます。
4. **機械が読める契約。** `contract --json` は 41 個のツールすべて（と、4.19 から `fit --rect` の別名で `alias_of` の印が付いた `crop`）を記述します。パーサーから作った入力スキーマ、出力スキーマ、役割、常に必要な FFmpeg の機能と条件つきで必要な機能、ドライランへの対応、あとで実行する検証のツール、目での確認が必要か、`mutates_input: false`。`provides` は、[`kajisho5/AI-video-production-OS`](https://github.com/kajisho5/AI-video-production-OS) の `CapabilityContract.provides` のために、それらをリポジトリをまたぐ Capability の id（`ffmpeg-skill.cut`、`ffmpeg-skill.loudness` など）で並べます。`docs/contract.md` を見てください。
5. **契約から作る MCP。** `mcp/server.py` は `tools/list` を契約から作ります。ツールの名前、順番、`inputSchema` がスクリプトとずれることはなく、テストが両者をバイト単位で同じに保ちます。
6. **機能の検出。** `doctor` は `ffmpeg -encoders / -decoders / -filters / -bsfs` を読み、ツールが必要とする部品（libx264、libass、zscale、loudnorm、xfade など）のどれがこのビルドにあるかを、作業が ffmpeg の中で失敗する前に報告します。
7. **わからないことは、無いことではない。** 一覧が読めないとき（パーサーの知らない並び、ffmpeg が 0 以外で終わった）、影響を受ける機能は `unknown` になります。`missing` にはせず、黙って `available` にもしません。入っているフィルターを無いと報告せず、検出の失敗を合格にもしません。
8. **結果を確かめる。** 出力を調べ、映像が変わったとき（字幕、重ね合わせ、クロップ、色、トランジション）はエージェントが `look.py` を実行して PNG を見ます。報告の `Look:` の行がその画像を名指すまで、報告は終わりません。音声だけの作業は `Look: not needed` と書きます。**「見る」のは呼び出したエージェント自身の視覚で、このスキルの機能ではありません。** `look.py` は PNG を描くだけで、このリポジトリのどこにも、顔、商品、被写体、フレームやシーンの「面白いところ」を見つけるものはありません。クロップや縦型化でフレームの特定の部分を残す必要があるとき（`fit.py --fit crop --crop-x/-y`、[ツール](README.ja.detail-tools.md#tools) を参照）、その PNG を見て位置を選ぶのはマルチモーダルなエージェントです。画像を見ない呼び出し側（スクリプトや、シートを見ない CLI の利用者）は、その判断を自分で渡す必要があり、既定は単純な中央のクロップです。同じく、`scenes.py --highlights` はシーンの候補を測った代わりの指標（`--rank-by audio` か `--rank-by duration`）で並べるだけで、内容では決して並べません。シートを見て判断に変えるのはエージェントです。
9. **報告のラベルは 1 つ。** 終わった作業は `Done:`、失敗や断りは `Failed:`、一部だけの結果は `Done:` で、足りない部分を `Notes:` に書きます。`Done (partially):` のような 3 つ目のラベルは使いません。
10. **元のファイルを残す。** 入力を上書きするツールはありません。出力は、指定が無ければ `<input>_<operation>.<ext>` という名前の新しいファイルで、テストが実行後にすべての入力のハッシュを取ります。
