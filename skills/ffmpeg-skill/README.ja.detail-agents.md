# SPEC・契約・MCP・機能検出の詳細

[README.ja.md](README.ja.md) の詳細です。この範囲の正確な仕様・数値・手順が必要なときだけ開いてください。英語版 [README.md](README.md) が正で、こちらと食い違う場合は英語版に従います。

<a id="built-for-agents"></a>

## エージェントのために作られている

<a id="what-is-spec"></a>

### SPEC とは

**SPEC**（Self-Producing Execution Contract）は、このプロジェクトの作者
[kajisho5](https://github.com/kajisho5) が、ツールの層の土台にしている型に付けた名前です。各ツールの
`input_schema`、つまり契約のうち CLI とフラグ単位でぴったり一致していなければならない部分は、コードの横で手書きしません。CLI が動くためにそもそも正しくなければならない唯一のもの、スクリプト自身の `argparse` のパーサーから、実行時に作られます。

具体的には、`scripts/_contract.py` の `_capture_parser()` がすべてのツールのスクリプトを読み込み、その `parse_args()` の呼び出しを横取りして、組み上がった生きたパーサーのオブジェクトを手に入れます。フラグ、型、選択肢、既定値、必須/位置引数、同時に使えないグループ、そのすべてです。`input_schema` はそのオブジェクトからそのまま作られます。（`ToolSpec` の残り、`role`、`capabilities`、`inputs`、`outputs`、`output_schema` は手書きの表 `TOOL_META` から来ます。パーサーが表せる事実ではないからで、パーサーから作られるのは `input_schema` だけです。）

- **契約** の各ツールの `input_schema` は、生きたパーサーから直接作られます。
- **SKILL.md は 2 段構え**（1.11.0）: エージェントが毎回読み込むファイルには、手順、依頼 → スクリプトの表、注意点ごとに 1 行を置き、長い説明は `references/gotchas.md` とほかの `references/` のファイルにあって、作業に必要なときだけ読まれます。
- **MCP サーバー**（`mcp/server.py`）は自分のスキーマを持ちません。`tools/list` は `input_schema` を含め、契約からそのまま変換されます。
- **ドキュメント**（`docs/contract.md` のフィールドの説明、[ツール表](README.ja.detail-tools.md#tools)）は同じ形を記述します。`tests/test_contract.py` は CI のたびに動き、それらがコードの実際の動きとずれたらビルドを失敗させます。ずれを見つけるもので、直してはくれません。

つまり、スクリプトの `argparse` のブロックにフラグを足せば、二度目の編集なしで `input_schema` と MCP のツール定義が更新され、遅れたドキュメントや `TOOL_META` の項目は黙ってずれるのではなく CI を失敗させます。更新し忘れる別の `input_schema` のファイルはありません。

<a id="machine-readable-contract"></a>

### 機械が読める契約

```bash
npx ffmpeg-skill contract --json            # または: python3 scripts/_contract.py --json
npx ffmpeg-skill contract --json --static   # 環境の検出なしで
npx ffmpeg-skill contract --json --tool cut # `tools` の下の 1 ツール分だけ（繰り返し可）: 約 950 KB ではなく約 60 KB
```

契約は動くコードから作られ、その横で保守されるものではありません。41 個のツールそれぞれ（`ffmpeg-skill/<name>`、と別名の `crop`）について、次のことを記述します。

| フィールド | 意味 |
|---|---|
| `input_schema` | ツールの argparse のパーサーから作られる: プロパティ、型、列挙、既定値、必須、位置引数の順番、同時に使えないグループ |
| `output_schema` | `--json` が出すもの: `status`、`output`、`commands`、`probe`、`output_identity`（書いたファイルの `{size, mtime_ns}`。`probe` 以外のすべてのツール）と、ツール固有のフィールド（`precision`、`checks`、`offset_seconds` など） |
| `role` | `analysis`、`analysis_and_execution`、`execution`、`verification` のどれか |
| `capabilities` | ツールが常に必要とする FFmpeg のエンコーダー、フィルター、ビットストリームフィルターと、あるフラグや入力のときだけ必要なもの |
| `supports_dry_run`, `supports_json`, `supports_json_brief` | 宣言ではなく、テストが測ったもの |
| `verification` | あとで出力に対して実行するツール（`probe`、`check`、`look`） |
| `requires_visual_verification` | 映像が変わった。コンタクトシートを見ること |
| `audio_only`, `video_required` | 音声だけの入力を受け付けるか断るか |
| `mutates_input` | 常に `false` |
| `stability` | コアの 12 個は `stable`、残りの 29 個は `beta`（4.0.0 から） |
| `idempotency_hint` | `bit_exact`、`content_equivalent`、`cached`、`environment_dependent` |

ツールの一覧の隣に、文書はトップレベルの `deprecated` の一覧を持ちます（1.10 から）。次のメジャーで消すもの、いつからか、代わりのもの、それがどの面にあるか。3.0.0 では空です。2.x の 2 つの項目、Python 3.9 と FFmpeg 5.x は、2.0 で消したものと一緒に `removed` に移り、`docs/contract.md` の「What 2.0 changed」と「What 3.0 changed」はそこから書かれています。

`contract_version`（2.0）はスキルのバージョンとは別なので、使う側は形を固定し、出どころとしてバージョンを読めます。文書はほかに、呼び出しの対応（構造化された引数 → argv）、成功と失敗の JSON の形（`{"status": "failed", "error": {"kind": "input | ffmpeg | output | missing_tool | timeout | verification | interrupted", "message": …}}`。断るときは安定したコードの `error.reason`、たとえば `output_exists` や `plan_inputs_changed` と、その裏付けの事実の `error.details` を足します。実行が自分で決めた警告、代替、飛ばした手順は `diagnostics` にあります）、そしてどのツールもシェルを動かさず、名指ししたスクリプト、`ffmpeg`、`ffprobe` 以外は実行しないことを記述します。フィールドごとの説明: [docs/contract.md](docs/contract.md)。

<a id="mcp"></a>

### MCP

```json
{"mcpServers": {"ffmpeg-skill": {"command": "python3", "args": ["/Users/you/.claude/skills/ffmpeg-skill/mcp/server.py"],
  "env": {"FFMPEG_SKILL_ROOTS": "/Users/you/Videos"}}}}
```

`FFMPEG_SKILL_ROOTS` は任意ですが、MCP では付けることを勧めます。付けると、すべてのツールが、名前を挙げたディレクトリ（`:` 区切り、Windows では `;`。システムの一時ディレクトリは許されたまま）のどれの下にも解決されない入力や出力を断ります。`error.reason: path_outside_roots` です。付けなければ、これまでどおりどのパスでも動きます。スキルが何を読み、書き、開くか: [SECURITY.md](SECURITY.md#what-you-install-and-what-it-touches)。

Windows では、Python を Microsoft Store から入れた場合にだけ `python3` が PATH にあります。python.org から入れた場合は `python`（または `py` ランチャー）です。MCP クライアントがサーバーの起動に失敗したと報告したら、上の `"command"` を `"python"`（または `where python` のフルパス）に変えてください。

`mcp/server.py` は自分のツールの表を持たない stdio の JSON-RPC の通信路です。`tools/list` は起動時に契約から、契約の順番で作られ、`inputSchema` は各ツールの `input_schema` から変換されます。既定ではコアの 12 個（`render`、`look`、`caption`、`export`、`check`、`fit`、`cut`、`audio`、`loudness`、`graphics`、`silence`、`probe`）だけを並べるので、クライアントはめったに直接呼ばない 29 個のスキーマのためにコンテキストを払わずに済みます。41 個すべてを並べるには `FFMPEG_SKILL_MCP_FULL=1` を設定します（`crop` のような別名は呼べますが、並びません）。並んでいてもいなくても、どのツールも `tools/call` で呼べます。これは構造化された引数を argv に対応させ、名指ししたスクリプトを実行します。生の `argv` の形も互換のために受け付け、正式ではないものとして印を付けます。`python3 mcp/server.py --list` はツールを表示し、`--call probe '{"inputs": ["a.mp4"]}'` はシェルから 1 つ実行します。

`json` や `progress` を並べる `inputSchema` はありません。これらはサーバーが自分で付ける通信路のフラグで、ツールの引数ではありません（2.0。1.x では `FFMPEG_SKILL_MCP_LEAN=1` でなければ並べていました）。まだ送ってくるクライアントも断りません。

`tools/call` の最中にエンコードの進み具合を受け取るには、`params._meta.progressToken` に文字列か整数を送ります。サーバーはそのトークンと、わかるときは今の FFmpeg の段の進み具合と残り時間を付けて `notifications/progress` を送ります。ツールの最終結果は別に届きます。ドライランとトークンの無い呼び出しは、進み具合の通知なしで結果を返します。

構造化された値がオプションとして読まれることはありません。`-` で始まる値（重ね合わせの文字 `-50%`）は `--flag=value` として渡し、`-` で始まる位置引数は `--` のあとに置きます。`probe`、`check`、`cropdetect` は `readOnlyHint` の注釈が付き、MCP ではファイルを書きません（その `plan` は、構造化された形でも生の `argv` でも断ります）。ほかのツールはすべて `destructiveHint` です。`overwrite` を付ければ既存のファイルを置き換えるからです。`docs/contract.md` の「MCP relationship」を見てください。

サーバーは `prompts` の機能も知らせます。エージェントが個々のツールの呼び出しを自分で組む代わりに名前で頼める、5 つの決まった手順のレシピです: `reel`、`podcast`、`multicam`、`delivery_check`、`hdr`。`prompts/list` はそれぞれの名前、説明、引数を返し、`prompts/get {name, arguments}` は合うテンプレートを埋めて、実行する実際のコマンドの行と、あとで確かめることを名指しした 1 つのテキストのメッセージを返します。これはレシピで、新しいツールの呼び出しではありません。プロンプトが名指しするコマンドの行は、どれも `tools/call`（か CLI）がすでに実行できるものです。

小さな編集の作業には、サーバーの `env` を
`{"FFMPEG_SKILL_MCP_TOOLS": "probe,cut,fit,export,check"}`
にします。クリップを調べ、切り、組み直し、書き出し、検査するツールが並びます。字幕には `caption` を足すか、`prompts/list` のレシピを使います。ツールの名前はカンマで区切り、応答は契約の順番を保ちます。`FFMPEG_SKILL_MCP_FULL=1` が優先され、すべてのツールを並べます。並んでいないツールも名前で呼べます。[名前のリストの契約](docs/contract.md#default-toolslist-surface-core-12-opt-in-for-all-41) を見てください。

| `tools/list` の設定 | 測った JSON-RPC の応答 | 1 トークン 4 バイトとしたおよそのトークン数 |
| --- | ---: | ---: |
| 既定の 12 個 | 75.4 kB | 19,000 |
| 全 41 個 | 193.8 kB | 48,000 |
| 上の 5 つのツールの編集用リスト | 26.4 kB | 6,600 |

バイト数は JSON-RPC の外側と最後の改行を含みます。トークン数はクライアントとトークナイザーによります。

<a id="capability-detection"></a>

### 機能の検出

```bash
npx ffmpeg-skill doctor          # 人が読む形
npx ffmpeg-skill doctor --json   # available / missing / missing_optional / unknown / detection / errors / tools / gpu_encoders / ffmpeg_security / ffmpeg_tested
npx ffmpeg-skill doctor --usage  # counts from the local usage record, when FFMPEG_SKILL_USAGE_LOG turned it on
```

`doctor` は `ffmpeg -encoders`、`-decoders`、`-filters`、`-bsfs` を読み、契約が宣言するすべての機能を、このマシンのビルドに対して解決します。機能ごとに 3 つの状態があります: `available`、`missing`、`unknown`。必要なものがすべてあれば 0、必要なものが無ければ 1、無いと証明されたものは無いが必要な機能がわからなければ 2 で終わります。検出を有効にしたとき（既定）、`contract --json` も `capabilities` の下に同じ一覧を持ちます。`doctor` はフォントも報告します。drawtext の既定のフォントファミリーと、`fonts.scripts`、つまり文字体系ごと（ja、zh、ko、ar、he、hi、bn、ta、th、lo、ru、el、latin）の `available`/`missing`/`unknown` と使うファイルです。「このマシンで韓国語の字幕を描けるか」に、作業のあとではなく前に答えます。`doctor --json` の `tools` はそれをツールごとの 1 つの答えにまとめます。`{"caption": {"usable": "no", "missing": ["filter:subtitles"], "fix": "..."}, ...}`。これで「`doctor` 全体が `ok` か」と「このマシンで `caption.py` を動かせるか」に別々に答えられます。素の Homebrew の `ffmpeg` は `subtitles`/`drawtext`/`zscale` のいらないツールには `ok` でも、`caption` 自身の `usable` は `"no"` です。

`doctor --json` の `gpu_encoders` は、この ffmpeg の *ビルド* に GPU を使うどのエンコーダー（`nvenc`、`videotoolbox`、`qsv`、`vaapi`、`amf`）が組み込まれているかを報告します。`-encoders` だけから読むので、機能が入っていることは示しても、このマシンの GPU やドライバーが実際に作業を受けるかは示しません（それには実際のエンコードが必要で、`doctor` の確認はそれをしません）。`ok` やツールの `usable` には影響しません。ツールが使う GPU の経路は、Apple Silicon の Apple VideoToolbox と、macOS 以外の NVIDIA NVENC（`h264_nvenc`/`hevc_nvenc`。SDR だけで、`ffmpeg -encoders` に載っているとき）で、頼んだときだけです。再エンコードするすべてのツールの `--hw`（VideoToolbox では h264/hevc/prores、NVENC では SDR の h264/hevc。AV1 は SVT-AV1 のまま）、`FFMPEG_SKILL_HW=1` で `export.py` の納品プリセット以外のすべてでこのマシンの既定にできます（プリセットは `--hw` を明示するか、プロジェクト全体なら `render.py --hw`）。VideoToolbox は Apple Silicon でだけ動き、どちらも既定にはなりません。ただし VideoToolbox には例外があり、 `libx264`/`libx265` の無いビルド（`h264_videotoolbox`/`hevc_videotoolbox` しかない LGPL の ffmpeg）は例外で、それが唯一のエンコーダーなので、再エンコードするすべてのツールと `export.py` のプリセットが `--hw` なしで使い、結果は `hw.source: "auto"` と言い、`doctor` は無い x264/x265 をツールを使えないとする代わりに `covered_by` の下に並べます（`--no-hw` なら CPU を頼めます）。CPU のエンコーダーに切り替えるのは、GPU のエンコーダーがビルドに無いときと、VideoToolbox や NVENC 自身が作業を断ったときで（結果の `hw.fallback`/`hw.notes` に報告。`h264_nvenc` を載せていても、ドライバーや GPU がすべての作業を断るマシンがあります）、ほかの ffmpeg の失敗は起きたとおりに報告し、やり直しません。どの結果も実際に動いた `encoder` を名指しし（自分では何もエンコードしない `batch.py` は `results` の各行で）、GPU のエンコードは画質が CRF と同等ではないという `notes` の行を足します。M4 Max で測ると x264/x265 の `medium` より 2–7 倍速く、同じ SSIM（`tests/bench_vt.py`）でのバイト数は SDR で 1.1–2.9 倍、HDR で 1.9–3.5 倍でした。これが既定ではなくフラグである理由です（`docs/design-decisions.md`）。NVENC は貢献者が 1 本のクリップで測りました（#694）。x264 の 2.7 倍速く、SSIM が少し高い代わりにバイト数は 1.28 倍でした。`doctor --json` の `hw` は、このマシンで動かせるか（`platform_ok`。macOS 以外では、ビルドに `h264_nvenc` か `hevc_nvenc` があるか）と、ここで既定か（`default_on`）を示します。

`doctor` はまた、FFmpeg のバージョンを、深刻度の高い FFmpeg の CVE の小さな日付つきの表と比べます（`doctor --json` の `ffmpeg_security`。出典は [ffmpeg.org/security.html](https://ffmpeg.org/security.html)、2026-10-22 に確認）。ffmpeg-skill は FFmpeg を同梱しないので、手元のビルドのデコーダーの不具合は、更新するまでそのままです。バージョンが、そのブランチで修正を含む最初の上流のリリースより古いとき（現在は CVE-2026-8461、MagicYUV デコーダーのヒープへの書き込み。8.0.3、8.1.2、9.0 で修正）、`doctor` は更新のコマンドつきで stderr に `warning:` の行を 1 つ出し、`ffmpeg_security.warnings` に並べます。助言であって失敗ではありません。`ok`、各ツールの `usable`、終了コードは変わりません。ディストリビューションのパッケージ（Ubuntu の `8.0.1-3ubuntu2`、Debian の `+deb13u1`）は古いバージョン番号のまま修正を取り込んでいることがあるので、その行はビルドが修正より古いと言うだけで、影響を受けるとは言いません。読めないバージョン（`N-12345-g…` のような git のスナップショット）には警告を出さず、何も取得しません。表はスキルに同梱されています。

**ローカルの使用記録。既定では無効です（#689）。** `FFMPEG_SKILL_USAGE_LOG=1`（または絶対パスのファイル）にすると、ツールを動かすたびに `~/.local/state/ffmpeg-skill/usage.jsonl`（`$XDG_STATE_HOME`。Windows では `%LOCALAPPDATA%`）へ JSON の行を 1 つ足します。中身はちょうど `{tool, version, status, kind, reason, flags, seconds, ffmpeg_major}` です。ツール、スキルのバージョン、`completed` か `failed`、失敗の `error.kind` と `error.reason` のコード、渡したオプションの名前（値は残しません）、かかった時間、FFmpeg のメジャーバージョンです。パス、ファイル名、引数の値、文章は記録せず、マシンの外には何も出ません。`npx ffmpeg-skill doctor --usage` は件数を JSON で出すので、望めばそれを issue に貼れます。消すにはファイルを削除します。書き込めない記録は stderr の警告になるだけで、実行は失敗しません。詳しくは [PRIVACY.md](PRIVACY.md#the-usage-record-off-unless-you-turn-it-on)。
