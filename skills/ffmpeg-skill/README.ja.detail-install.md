# インストール・更新・動作環境・安定性の詳細

[README.ja.md](README.ja.md) の詳細です。この範囲の正確な仕様・数値・手順が必要なときだけ開いてください。英語版 [README.md](README.md) が正で、こちらと食い違う場合は英語版に従います。

<a id="install"></a>

## インストール

今どこから入れられるか。それぞれの方法は表の下に書いてあります。

| 方法 | 対象 | コマンドかリンク |
|---|---|---|
| npm | Claude Code、Cursor、Codex のスキルのフォルダ | `npx ffmpeg-skill`（[npmjs.com/package/ffmpeg-skill](https://www.npmjs.com/package/ffmpeg-skill)） |
| Claude Code のプラグイン | Claude Code 2.1.275 以降（2.1.69 から 2.1.274 は下の 2 つのコマンド） | `/plugin install ffmpeg-skill --marketplace kajisho5/ffmpeg-skill` |
| Codex のプラグイン | Codex CLI | `codex plugin marketplace add kajisho5/ffmpeg-skill --sparse .claude-plugin`、続けて `codex plugin add ffmpeg-skill@ffmpeg-skill` |
| Gemini CLI の拡張機能 | Gemini CLI | `gemini extensions install https://github.com/kajisho5/ffmpeg-skill` |
| MCP サーバー | シェルの無いクライアント | `npx -y ffmpeg-skill mcp`（[MCP](README.ja.detail-agents.md#mcp) を参照） |
| MCP Registry | レジストリから入れるクライアント | `io.github.kajisho5/ffmpeg-skill`（[項目](https://registry.modelcontextprotocol.io/v0/servers/io.github.kajisho5%2Fffmpeg-skill/versions/latest)）。リリースのワークフローが npm のあとに新しいバージョンを公開し、レジストリの手順が失敗すると項目は前のバージョンのままになります |
| GitHub のリリース | 固定したコピー | [リリース](https://github.com/kajisho5/ffmpeg-skill/releases) |

掲載状況は変わることがあるので、最新は英語版 [README.md](README.md) で確認してください。ここに書いた時点では、まだどのディレクトリにも載っていません。Claude のプラグインのディレクトリは、スクリプトやプログラムを含むプラグインを Anthropic が Verified とした組織からしか受け付けず、それを申し込む方法がまだ無いので、申請は保留しています（ツールは Python のファイルなので、テキストだけの版では動くものが何も入りません）。Cursor Marketplace、Gemini CLI の拡張機能のギャラリー、Glama には申請済みで、審査かクロールを待っています。載ったらこの表に行が増えます。それまでは上の方法がすべてです。

```bash
npx ffmpeg-skill              # Claude Code   → ~/.claude/skills/ffmpeg-skill
npx ffmpeg-skill --cursor     # Cursor        → ~/.cursor/skills/ffmpeg-skill
npx ffmpeg-skill --codex      # Codex         → ~/.agents/skills/ffmpeg-skill（Cursor もこの場所を読みます）
npx ffmpeg-skill --all        # 3 つすべて
npx ffmpeg-skill setup        # このマシンで見つかったすべてのエージェントに。FFmpeg が無ければそれも入れ、最後に doctor
npx ffmpeg-skill --project    # このプロジェクトに → ./.claude/skills/ffmpeg-skill
npx ffmpeg-skill --dir ./my-skills
npx ffmpeg-skill --uninstall  # 選んだ先から取り除く（--codex は古い ~/.codex/skills の場所も片付けます）
```

Claude Code のプラグインとして（Node は不要、`claude plugin update` で更新）。このリポジトリが自分自身のプラグインのマーケットプレイスです。

```bash
/plugin install ffmpeg-skill --marketplace kajisho5/ffmpeg-skill      # Claude Code 2.1.275 以降で
claude plugin marketplace add kajisho5/ffmpeg-skill --sparse .claude-plugin   # 2.1.69 から 2.1.274: マーケットプレイスを足し、
claude plugin install ffmpeg-skill@ffmpeg-skill                               # そこから入れる
```

同じリポジトリは、ほかに 2 つのホストでプラグインとして入ります（Codex CLI 0.167 と Gemini CLI 0.68 で確認）。

```bash
codex plugin marketplace add kajisho5/ffmpeg-skill --sparse .claude-plugin   # Codex: マーケットプレイスを足し、
codex plugin add ffmpeg-skill@ffmpeg-skill                                   # 続けてプラグインを
gemini extensions install https://github.com/kajisho5/ffmpeg-skill   # Gemini CLI（リポジトリ全体を複製します。下を参照）
```

エージェントを問わないマーケットプレイスの [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json) は、Claude のマーケットプレイスと同じ、リリースが作る `plugin` ブランチのディレクトリを指します。Codex は `.claude-plugin` の sparse checkout なしでそれを足せます（Codex CLI 0.171.0 で確認）。

```bash
codex plugin marketplace add kajisho5/ffmpeg-skill
codex plugin add ffmpeg-skill@ffmpeg-skill
```

これらのホストがプラグインのスキルを見つけるのは `skills/ffmpeg-skill/SKILL.md` だけで、これはルートの `SKILL.md` から作ったコピーです（`.github/scripts/build_plugin_skill.py`。古くなるとテストが失敗します）。Cursor のプラグインのマニフェスト（`.cursor-plugin/plugin.json`）は Cursor Marketplace のためにリポジトリにあります。Cursor の説明に従っていますが、まだ審査を通っていません。Codex のマニフェストは [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) です。Claude と Cursor のマニフェストは変わっていません。

プラグインはスキルを `ffmpeg-skill:ffmpeg-skill` という名前空間に置きます。マニフェストは、バージョンがリリースごとに自動で追従する [.claude-plugin/plugin.json](.claude-plugin/plugin.json) と、[.claude-plugin/marketplace.json](.claude-plugin/marketplace.json)（と対応する [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json)）です。後者は `plugin` ブランチの `ffmpeg-skill/` ディレクトリを名指しします。動いているスキルが読む 2.7 MB で、リリースごとに作り直され、28 MB のリポジトリではありません。`--sparse .claude-plugin` は Claude のマーケットプレイスのチェックアウトも小さく保ちます（3.4.0 で測ると、Claude Code 2.1.322 で 50 MB ではなく 1.1 MB、Codex 0.167 で 66 MB ではなく 2.2 MB）。付けなくてもインストールは同じで、そのチェックアウトが大きくなるだけです。`git-subdir` の出どころには Claude Code 2.1.69 以降が必要です（Ubuntu 22.04 のように git が 2.39 より古いところでは 2.1.288 以降。Claude Code の変更履歴によるもので、ここでは動かしていません）。それより古ければ Claude Code を更新するか `npx ffmpeg-skill` を使ってください。2.17.1 より前の README にあった 1 行の `claude plugin install kajisho5/ffmpeg-skill` は、マーケットプレイスのファイルが無かったので動きませんでした。

Gemini CLI はその大きさの例外です。リポジトリの URL での `gemini extensions install` は既定のブランチを複製するので、そのインストールは plugin ブランチではなくリポジトリ全体（約 28 MB: テスト、評価、デモのギャラリー）です。動きますし、ここに挙げた方法でスキルに必要なもの以上をコピーするのはこれだけです。

Node なしで: このリポジトリを複製し、`SKILL.md`、`package.json`、`LICENSE`、`scripts/`、`templates/`、`mcp/`、`references/` と、1 ファイルだけ `docs/contract.md` を、エージェントのスキルのディレクトリにコピーします。これが `npx ffmpeg-skill` の入れるもので、それに、パッケージが入れないメンテナーの記録の `references/process-pitfalls.md` が加わります。`docs/` の残りはコピーしないでください。複製では約 14 MB のデモのギャラリーの GIF で、どのツールも読みません。`templates/` が無いと `--template` はどれも書き出せず、`package.json` が無いと契約はバージョンを unknown と報告します。

入れたあとに:

```bash
npx ffmpeg-skill doctor           # 必要な FFmpeg の部品はすべてあるか
npx ffmpeg-skill contract --json  # エージェントフレームワークに見えるもの
```

FFmpeg 本体:

| OS | コマンド |
|----|---------|
| macOS | `brew install ffmpeg-full` のあと `PATH` に置きます（下記）。素の `ffmpeg` のフォーミュラには subtitles、drawtext、zscale のフィルターがありません |
| Ubuntu / Debian | `sudo apt install ffmpeg` |
| Windows | `winget install Gyan.FFmpeg` |

**macOS では `ffmpeg-full` は keg-only です。** Homebrew はリンクせずに入れるので、`brew install ffmpeg-full` のあとも `PATH` の `ffmpeg` は軽い `ffmpeg` のフォーミュラのまま（ほかのフォーミュラの依存としてよく入っています）か、`ffmpeg` が無いままです。**`PATH` の `ffmpeg` が Homebrew の軽いフォーミュラなら、スキルは同じ Homebrew の場所の `ffmpeg-full` を自分で使います**（`ffmpeg` も `ffprobe` も `opt/ffmpeg-full/bin` から。`doctor` がそう言い、`doctor --json` が `ffmpeg_path` / `ffmpeg_source` を示します）。`PATH` のほかの `ffmpeg`（tap のビルド、MacPorts、静的なダウンロード）はそのまま使います。`PATH` に `ffmpeg` がまったく無いとき、またはシェル全体で使いたいときは、次の 2 つのどちらかをします。

- **`PATH` の先頭に置く。** シェルのプロファイルに `export PATH="$(brew --prefix ffmpeg-full)/bin:$PATH"` を足します。`brew --prefix ffmpeg-full` は変わらない `opt/` のパスなので更新しても残りますが、プロファイルを読んだシェルから起動したプロセスにしか届きません。
- **軽いフォーミュラの上にリンクする:** `brew unlink ffmpeg 2>/dev/null; brew link --overwrite --force ffmpeg-full`。どのプロセスもこれを見つけますが、`brew doctor` はリンクした keg-only のフォーミュラについて警告し、軽い `ffmpeg` を更新すると、何も言わずに軽いビルドがまた上にリンクされたことがあります。更新のあとは `command -v ffmpeg` がまだ `ffmpeg-full` の中を指すかを確かめ、指していなければリンクをやり直します。

<a id="updating"></a>

### 更新

リリースはよくあります（週に何度も出ることが多い）。入れた方法に合った更新の方法を使ってください。

```bash
grep '"version"' ~/.claude/skills/ffmpeg-skill/package.json   # 入っているバージョン（Cursor: ~/.cursor/skills、Codex: ~/.agents/skills）
npm view ffmpeg-skill version                                  # 最新のリリース
npx ffmpeg-skill@latest setup                                   # 見つかったエージェントごとに入れるか新しくする。FFmpeg が無ければシステムのパッケージマネージャーを動かすことがある
npx ffmpeg-skill@latest setup --preview                         # インストール先と FFmpeg の処理を表示。インストールも doctor も実行しない
npx ffmpeg-skill@latest setup --no-ffmpeg                       # 同じことをパッケージマネージャーなしで。doctor は動く（FFmpeg が無ければ 0 以外）
npx ffmpeg-skill@latest --cursor                                # setup なしでエージェント 1 つ（--claude、--codex も）。doctor は飛ばす
npx ffmpeg-skill@latest --project                               # 同じプロジェクトのディレクトリから実行する
npx ffmpeg-skill@latest --dir ./my-skills                        # 前と同じ親ディレクトリを使う
```

管理対象のマシンでは、先に `setup --preview` でスキルのインストール先と
パッケージマネージャーの処理を確認できます。`ffmpeg -version` が動くかを確認するだけで、
スキルのファイルは書き込まず、パッケージマネージャーや `doctor` も実行しません。
パッケージマネージャーを使わない場合の確認には `--no-ffmpeg` も指定します。
`npx` 自体はプレビューが始まる前に npm パッケージを取得する場合があります。
入手済みのパッケージをオフラインで確認するには
`node /path/to/ffmpeg-skill/bin/install.js setup --preview` を実行します。
確認と承認が済んだら、`--preview` を外してインストールします。

プラグインと拡張機能で入れた場合:

| ホスト | 更新 | 取り除く |
|---|---|---|
| Claude Code | `claude plugin marketplace update ffmpeg-skill` のあと `claude plugin update ffmpeg-skill@ffmpeg-skill` を実行します。反映には Claude Code を再起動します。 | `claude plugin uninstall ffmpeg-skill@ffmpeg-skill` を実行します。 |
| Codex CLI | 0.167.0 では `codex plugin marketplace upgrade ffmpeg-skill` を実行します。設定したマーケットプレイスが更新されたルートを返すと、Codex は設定済みのプラグインのインストールのキャッシュを新しくしようとします。 | `codex plugin remove ffmpeg-skill@ffmpeg-skill` を実行します。 |
| Gemini CLI | 出どころから変更を取り込むには `gemini extensions update ffmpeg-skill` を実行します。 | `gemini extensions uninstall ffmpeg-skill` を実行します。どちらの変更のあとも Gemini CLI のセッションを再起動します。 |

Claude Code のプロジェクトかローカルのインストールでは、`claude plugin update` と `claude plugin uninstall` の両方に、合う `--scope project` か `--scope local` を足します。Claude Code 2.1.281 より前では、このフラグを省くと `plugin update` はユーザーのスコープになります。

Codex CLI 0.167.0 で、マーケットプレイスは最新なのにキャッシュしたプラグインが古いままなら、
リリースが `plugin` ブランチに届いたあとで `codex plugin add ffmpeg-skill@ffmpeg-skill` をもう一度実行します。
これは別に取り除かなくてもキャッシュを新しくし、Codex のユーザーの設定でプラグインを有効にします。

手でコピーしたもの（上の「Node なしで」）は、新しい複製かリリースから同じファイルをもう一度コピーし、古いものを置き換えて更新します。

`npx ffmpeg-skill@4.1.3` はそのバージョンそのものを入れます。動かしたくない環境に。2 つのバージョンの間で何が変わったかは [CHANGELOG.md](CHANGELOG.md) にあり、リリースごとに短い節が 1 つあります。4.x の中では、更新しても 12 個の安定版のツールの呼び出しは壊れません（[安定性](#stability) を参照）。

<a id="troubleshooting-an-installed-copy"></a>

### インストールしたコピーを調べる

確認は、別のシェルだけでなく、スキルを動かす環境で行います。最初のコマンドは、インストールしたコピーの `scripts/` があるディレクトリから実行します。`npx ffmpeg-skill`、Claude Code のプラグイン、手でコピーしたものではスキルそのもののディレクトリ、Codex のプラグインではプラグインのいちばん上のディレクトリ（`skills/` を含むもの）です:

```bash
python3 scripts/_contract.py doctor --json  # from the directory that holds scripts/
npx ffmpeg-skill doctor --json              # checks the invoked npm package, not a plugin copy
```

- **ターミナルでは動くのにエージェントでは動かない。** `ffmpeg_path` と `ffprobe_path` を、エージェントから見えるバイナリと比べます（3.13.0 より古いコピーはこれを報告しません。先に更新します。[更新](#updating) を参照）。2 つのバイナリは同じビルドのものを使い、ホストが受け継ぐ PATH を変えたらホストを再起動します。Python を直接呼ぶコマンドが失敗するなら `python3 --version`（3.10 以上）を確かめます。Windows で `python3` が無ければ `python` か `py -3` を使います。
- **あるツールだけ動かない。** インストールしたコピーの報告の `tools`（たとえば `tools.stabilize`）で、そのツールの `usable` と、あれば `fix` を見ます。全体の状態の読み方は [すぐに始める](README.ja.detail-overview.md#quick-start) にあります。
- **エージェントがまだ古いバージョンを使う。** 報告の中の、インストールしたコピーの `version` を見て、そのインストールの方法の [更新](#updating) に従います。npm のコマンドが新しいバージョンを報告しても、エージェントのコピーが更新されたことにはなりません。

<a id="requirements"></a>

## 動作環境

- FFmpeg 6.1 以上（3.0.0 で 5.x をやめ、古いビルドは断ります）。少なくとも 1 つのツールが必要とするもの（なので `doctor` の `ok` にはすべてが必要）: `libx264`、`aac`、そして `drawtext`、`subtitles`（libass）、`loudnorm`、`xfade`、`acrossfade`、`amix`、`overlay`、`scdet`、`silencedetect`、`cropdetect`、`tile`、`tpad`、`boxblur`、`hqdn3d`、`yadif`、`reverse`、`rotate`、`showwaves`、`v360`、`xstack`、`vidstabdetect`/`vidstabtransform`（libvidstab、`stabilize.py` だけ）のフィルター。`doctor --json` はこれらを `capabilities.required` に並べます。使うフラグのときだけ必要なもの: `libx265`、`prores_ks`、`libzimg` / `zscale`、`libmp3lame`、`libopus`、`libvorbis`、`ass` フィルター。どれがあるかは `doctor` が言います。apt と gyan.dev のビルドにはすべて入っています。Homebrew のボトルには `libass` / `libfreetype` / `libzimg` の無いものがあり、`doctor` は無いと報告します。
- Python 3.10 以上、標準ライブラリだけ（3.0.0 で 3.9 をやめました）
- Node 16 以上は `npx` のインストーラーにだけ必要です

`doctor` 自身の確認の呼び出し（`ffmpeg -filters`/`-encoders`/`-bsfs`/`-version`）は 10 秒でタイムアウトし、いつまでも待たずに `failed` と報告します。これらは速いはずのものです。各ツールの実際のメディア処理の `ffmpeg` の呼び出し（cut、fit、caption など）は `--timeout`（既定 1800 秒、`FFMPEG_SKILL_TIMEOUT`、`0` = 上限なし）の下で動きます。上限を超えるとプロセスを終了させ、途中までの出力を消し、`kind: timeout`（終了コード 124）として失敗を報告します。正当に長い `--accurate` の再エンコードは、上限なしで動かすのではなく上限を上げてください。`-nostdin` を常に渡すので、stdin を待って止まる ffmpeg のプロセスは起きません。

<a id="stability"></a>

## 安定性

4.x はツールごとに約束を分けます。コアの 12 個（`contract --json` の `stability: stable`）は、3.x ですべてのツールがそうだったように、ツールの名前、CLI の引数、JSON の出力のキー、終了コードを 5.0 まで動くまま保ちます。残りの 29 個（`beta`）は、`deprecated` で 1 マイナーの予告のあと、マイナーリリースで引数や出力のキーを落としたり名前を変えたりすることがあります。何を約束し何を約束しないかの全体と、3 段階の非推奨の方針は [docs/contract.md](docs/contract.md#stability-guarantee-4x) にあります。すべてのツールの引数の名前をスナップショットに固定するテストがこれを守らせるので、壊す変更はパッチにまぎれ込まずに CI を失敗させます。リリースはまとめて出します。関係する修正と機能は、マージしたプルリクエストごとに 1 バージョンではなく、1 つのバージョンとして一緒に出すので、依存するプロジェクトから見ると段の数が少なく、1 段が大きくなります。`main` ではなく、タグの付いたバージョンに固定してください。2.0.0 は 1.10.0 から予告していた 5 つの変更を行いました。`--crf` を消して `--quality` に（プリセットがエンコーダーを選ぶ `export.py` を除く）、`--overwrite` なしでは既存の出力を断る、`probe` の `hdr` を本物の HDR の信号に絞る、`json`/`progress` を MCP のスキーマから外す、`result_v2` のプレビューの取り下げ。何を変えればよいかとともに [docs/contract.md](docs/contract.md#what-20-changed) と `contract --json` の `removed` に並んでいます。3.0.0 は 2 回目の破壊的な変更です。FFmpeg 5.x と Python 3.9 の対応をやめ（2.14.0 と 2.10.9 で予告）、`cut.py` が `.mp4`/`.mov` のコピーのエディットリストを残し、SDR の HEVC の素材を HEVC のままにし、既定で `--vfr-guard sampled` を使うようにし（`--no-edit-list`、`--no-keep-hevc`、`--vfr-guard average` で 2.x に戻ります）、`cut.py` の `precision`（今はいちばん不正確な区間のもの）と `keyframe_snapped`（今は `start_snapped` と同じ）の意味を変えました（`contract_version` 2.0）。[docs/contract.md](docs/contract.md#what-30-changed) を見てください。4.0.0 は 3 回目です。約束をツールごとに分け（上記）、動画の納品が必要な性質を満たさないとき `export.py` が 0 以外で終わるようにし、`fit.py --duration` が 1.15 倍を超える時間の変更の前に `--method` を求めるようにし、納品テンプレートで内容の検査を有効にし、使えない入力にそれぞれの `error.reason` を与えました。[docs/contract.md](docs/contract.md#what-40-changed) を見てください。

<a id="docs"></a>

## ドキュメント

| | |
|---|---|
| [docs/use-cases/](docs/use-cases/README.md) | 6 つの依頼を最初から最後まで: 何と頼むか、コマンド、結果、確かめること（英語） |
| [README.md](README.md) | 英語版 README（開発者向けの「Development」の節を含む） |
| [CONTRIBUTING.md](CONTRIBUTING.md) | 範囲、開発環境、テスト、プルリクエストに求めること |
| [docs/roadmap.md](docs/roadmap.md) | 1.8.0 からのリリースの歴史。マイナーごとに 1 つのテーマで、出して評価済み、出して評価待ち、予定のどれかの印つき。2.0.0 でそこから何を消すか |
| [docs/design-decisions.md](docs/design-decisions.md) | 不具合に見えて実は判断である動きと、その理由と固定するテスト。不具合を報告する前に読んでください。4.26.5 より後のものは [docs/design-decisions.d/](docs/design-decisions.d/) に 1 件 1 ファイルで置きます |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Contributor Covenant 2.1。報告は SECURITY.md の窓口を通します |
| [SECURITY.md](SECURITY.md) | 問題を非公開で報告する方法 |
| [SKILL.md](SKILL.md) | エージェントが読むもの: 手順、依頼 → ツールの対応、音声だけのときの決まり、報告の形、落とし穴 |
| [references/scripts.md](references/scripts.md) | 全ツールのフラグごとの説明 |
| [references/scripts.md § Verdict thresholds](references/scripts.md#verdict-thresholds-what-passes) | `verified` と `check.py` の行の裏にあるすべての数（許容範囲、無音のレベル、プラットフォームごとのラウドネスと長さ）と、それぞれがどの定数やフラグから来るか |
| [references/devices.md](references/devices.md) | 実機についての記録（iPhone の HDR、GoPro、DJI、画面録画） |
| [references/ci-platform-pitfalls.md](references/ci-platform-pitfalls.md) | 一度調べた OS ごとの ffmpeg/CI の動きの違い。Windows/macOS だけで落ちるテストを調べ直す前に読んでください |
| [references/process-pitfalls.md](references/process-pitfalls.md) | 一度やった進め方の間違い（機能の一覧を狭めて固定したテストを壊す、この環境でできない git/GitHub の操作をやり直す、本物のプラットフォームの違いと気づかずに試験データを作り直す）。生きた記録で、繰り返したら書き足します |
| [docs/contract.md](docs/contract.md) | 実行の契約のフィールドごとの説明、MCP との関係、計画する側がどう使うか |
| [examples/README.md](examples/README.md) | 自然な言葉の依頼とその裏のコマンド、`brand.json`、`project.json`、一括処理のレシピ |
| [tests/fixtures/README.md](tests/fixtures/README.md) | 取得したものと作ったものの FFmpeg の一覧、どれがどちらか |
| [CHANGELOG.md](CHANGELOG.md) | リリースごとの変更 |

<a id="support"></a>

## 支援

このスキルで時間が浮いたなら、[GitHub Sponsors](https://github.com/sponsors/kajisho5) で保守を支えられます。issue やプルリクエストも同じくらい歓迎します。

<a id="license"></a>

## ライセンス

[MIT](LICENSE)

ffmpeg-skill は、お使いの FFmpeg のビルドを別の実行ファイルとして動かします。FFmpeg には FFmpeg のライセンスがあります。
LGPL のビルドは、使えれば SVT-AV1 や VideoToolbox のようなエンコーダーを含められます。
libx264、libx265、libvidstab のような GPL の部品を含むビルドは GPL の条件に従います。
これは既定の x264/x265 のエンコードの経路と、`stabilize.py` が使う vid.stab のフィルターに関わります。
FFmpeg は `--enable-nonfree` で構成したビルドを再配布できないものとしています。`doctor` は選んだ実行ファイルが報告するライセンスを表示します。
[FFmpeg のライセンスと配布についての情報](https://ffmpeg.org/legal.html) を見てください。
