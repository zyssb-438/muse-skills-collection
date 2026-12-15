# 41 ツールと音声入力の詳細

[README.ja.md](README.ja.md) の詳細です。この範囲の正確な仕様・数値・手順が必要なときだけ開いてください。英語版 [README.md](README.md) が正で、こちらと食い違う場合は英語版に従います。

<a id="tools"></a>

## ツール

公開ツールは 41 個で、すべて Python 3.10 以上の標準ライブラリだけで書かれ、どれも `--help`、`--dry-run`、`--json`、`--plan FILE`（あとで `render.py` が実行する計画として書いたドライラン）を持ち、失敗すると 0 以外で終わって stderr に理由を書きます。`--json-brief`（1.11.0）は同じ結果の文書を、呼び出し側が使う部分だけに絞って出します。status、output、`verified`、出力を調べた結果の短い `summary`、ツール自身のキー、そしてコマンドの行の代わりにコマンドの数で、バイト数はおよそ 3 分の 1 です。`--json` 自体は変わりません。`export.py`、`render.py`、`batch.py`（プリセットかプロジェクトが決める）以外の再エンコードするツールはすべて `--codec h264|hevc|av1|prores` と `--quality N`（1.8）を受け取り、`export.py` と同じく `--hw`/`--no-hw`（Apple Silicon の Apple VideoToolbox、明示したときだけ。[機能の検出](README.ja.detail-agents.md#capability-detection) を参照）も受け取ります。`audio.py --music-start` / `--effects-start` 以外の時間フラグは、秒、`mm:ss`、`hh:mm:ss.fff`、SMPTE の `hh:mm:ss:ff` を受け付け、`@fps` を付けられます（1.9）。この 2 つのフラグは数値の秒だけを受け付けます。

**Analysis and inspection**（分析と確認）

| ツール | すること |
|---|---|
| `probe.py` | 長さ、fps（+ VFR の検出）、解像度、コーデック、ビット深度、Dolby Vision を含む HDR の形式（`hdr` は本物の PQ/HLG/DV の伝達特性のときだけ、`bt2020_or_hdr` は BT.2020 の SDR でも）、色空間、回転、すべての音声ストリーム。`--analyze` は Log の映像を見分けます |
| `scenes.py` | シーンの切れ目、音のピーク、見どころの候補（`--rank-by audio` は大きい順、`--rank-by duration` は長い順。どちらも代わりの指標で「いちばん良い」ではありません）とシーンごとのシート。`cut.py --segments` 用のカットリスト。`--beats` は音楽のビートの格子（テンポ、ビートの時刻、確からしさ）を測り、`--shots` は測ったオプティカルフローで各ショットを static/pan/motion に分け、`--audio-peaks` は秒ごとの dBFS を並べ、`--speech` は話し声と音楽の比を報告します（分類ではありません） |
| `look.py` | コンタクトシート、1 枚のフレーム、並べての比較を PNG で書き出し、エージェントが作ったものを見られるようにします。`--safe NAME` はプラットフォームの UI が隠す部分に色を付け、`--guides title,action,4:3` は放送のセーフエリアを描きます（PNG の上だけ） |

**Editing**（編集）

| ツール | すること |
|---|---|
| `cut.py` | イン/アウトや複数区間のカット。まず劣化なしの `-c copy`、だめなら再エンコード。`--accurate` で映像はフレーム単位、音声はサンプル単位で正確に切ります。`--smart` は H.264 をフレーム単位で正確に切り、カット点の途中の GOP だけを再エンコードし（素材に合わせ、そのパケットとフレームで確かめます）残りはコピーします。SDR の HEVC の素材は HEVC で再エンコードし（x264 にするなら `--no-keep-hevc`）、`.mp4`/`.mov` 1 本のコピーはエディットリストを残すので、キーフレームがあとにずれない限り映像は `--start` から始まります（ずれたときは `start_snapped` がそう言います。2.x と同じずれた始まりにするなら `--no-edit-list`）。`snapped_segments` はコピーがどこに着地しうるかを、切り出したキーフレームと照らして示します（`copy_drift_large` は `--accurate` を勧めます）。VFR の確かめ方は `--vfr-guard` で選びます（既定は `sampled`）。`precision` を報告します。`--snap beats` はイン/アウト点を測ったビートに動かし、測れる拍が無ければ断ります。`--remove A-B,...` は区間を落として残りを残します |
| `join.py` | クリップを端と端でつなぎ（既定。`--transition fade` などの xfade トランジションならクロスフェードします）、サイズ、fps、サンプルレート、チャンネルのレイアウトをそろえます（いちばん広いクリップのもの、または `--channels`）。音声だけの入力は音声としてつなぎます。`--list parts.txt` は生成した部品（TTS の行など）を読み、まずすべてを確かめます。無い、空、読めない部品は 1 回の断りですべて名指しするか、`--on-missing skip` で飛ばして報告します。`--copy --transition none` はストリームが合うクリップをストリームコピーでつなぎ、あとで測り、合わなければ名指しして断ります。`--transition none --audio-lead S` / `--audio-lag S` は J カット / L カットを作ります（次の音が映像より S 秒早く始まる / 最後の音が映像の切り替わりのあと S 秒続く。同期は保たれます） |
| `silence.py` | 無音（デッドエア）を見つけて取り除きます（ジャンプカット）。話し声の前後に余白を残し（`--margin`、前後に 0.2 秒）、カットリストを表示・書き出すか、素材から出力への時刻の対応を書きます（`--timemap`、JSON か CSV）。すべてのカット点のレベルを報告し、息や語尾にかかりそうなところに警告を出します。`--filler` はフィラー（言いよどみ）も取り除きますが、音声認識エンジンが時刻を付けたところだけです。`--speech-aware` は文の中の息つぎを残し、文の切れ目の間だけを切ります。`--filler` とは同じ `keep_ranges()` で組み合わさります。`--margin-lead` / `--margin-tail` は話し声の前と後に残す量を変え、単語の時刻があれば `--sentence-min-silence` / `--sentence-margin-tail` で、文の終わり（文字起こしの句読点）のあとの間に独自の下限と余白を与えます |
| `fit.py` | 尺（大きな速度変化には方法を選ぶ）、縦横比（パッド、クロップ、ぼかしの塗り）、正確なサイズに合わせます。`--rect W:H:X:Y` は正確なピクセルの箱を拡大縮小なしで切ります（`W:H` だけなら中央。`crop.py --x --y --width --height` は同じコードを動かす別名です）。`picture` は書き出したフレームを測ります。`crop_check` は捨てた部分の動きや細部に印を付け、`--crop-x`/`--crop-y` を提案できます。90/180/270 度の回転、上下左右の反転、固定 fps への変換も。 |
| `cropdetect.py` | すでにある黒い帯（レターボックス/ピラーボックス）を測り、それを取り除く `fit.py --rect` 用の矩形を報告します。分析だけで、ファイルは書きません。`--motion-centre` は代わりに秒ごとの動きの中心を報告します。9:16 への組み直し用で、報告だけです。クロップを選ぶのは呼び出したエージェントで、自動の組み直しはしません |
| `deinterlace.py` | インターレースの素材をデインターレースします（`yadif`）。`--mode frame`/`field`、`--parity` |
| `denoise.py` | 映像のノイズや粒子を減らします（`hqdn3d`）。`--strength low/medium/high` か、空間/時間方向の値を個別に |
| `redact.py` | 正確なピクセルの矩形を、クリップ全体にわたってぼかす、モザイクにする、または（`--mode delogo`）周りから補間して消します。矩形は与えられたものです。顔、ナンバープレート、ロゴを見つけるものはここにはなく、`delogo` は縁を混ぜるもので、インペインティングではありません |
| `sphere.py` | 360 度/全天球の映像から平らな（直線的な）視野を取り出します（`--yaw --pitch --roll --h-fov --v-fov`）。被写体の追跡はなく、与えた向きだけです |
| `straighten.py` | 水平線の補正のために任意の角度で回転します（`--degrees`、`--fit crop/pad`）。`fit.py --rotate` のちょうど 90 度の回転とは別のものです |
| `insert.py` | 静止画を、音の無い、決まった長さの動画クリップ（タイトルカード、エンドスレート）にします。正確なフレームサイズ / fps で、Ken Burns のズーム/パンも付けられます |
| `background.py` | 単色または 2 色のグラデーションのクリップを、正確なサイズと長さで作ります。入力ファイルはいりません。`--transparent` は、グラフィックスを描くための完全に透明なキャンバスを書きます（ProRes 4444、QuickTime Animation、PNG、アルファつきの VP9） |
| `reverse.py` | 逆再生（映像と、`--no-audio` でなければ音声も） |
| `stabilize.py` | 2 パスの手ぶれ補正（`vidstabdetect`/`vidstabtransform`） |
| `sequence.py` | 連番（`frame_%04d.png`）またはグロブに合う静止画を動画にします |
| `waveform.py` | 音声トラックを波形やスペクトルの動画にします。カット時刻の波形の PNG には `--at` を、`--platform`、`--title`、焼き込み字幕つきの動画のオーディオグラムには `--image` を使います |
| `freeze.py` | 1 つのフレームを N 秒止めます（`--at`、`--hold`、`--mode insert/extend`）。エンドカードの静止や、笑いの間に |
| `pad.py` | タイムラインの最初や最後に黒/無音の余白を足します（`--start`、`--end`）。フレームごとに帯を付ける `fit.py --fit pad` とは別のものです |
| `speedramp.py` | `--segment START-END:FACTOR`（繰り返し可）で、クリップのタイムラインに沿っていくつかの一定速度を段階的に切り替えます。1 つの区間なら `--speed F --start A --end B` でも指定できます。クリップ全体を 1 つの速度にする `fit.py` とは別のものです |
| `loop.py` | クリップを `--times` N 回、または目標の `--duration` まで繰り返します。背景のループや、決まった枠の長さを埋めるのに。`--crossfade` はつなぎ目をなめらかにし、`--boomerang` は順再生のあと逆再生します |
| `broll.py` | ある時間だけ A ロールの上に B ロールのクリップを挟み（`--insert B --at T --duration D`、繰り返し可）、また戻ります。既定では A の長さと音声は変わりません |
| `metadata.py` | `TIME TITLE` のテキストファイルからコンテナのチャプターマーカーを、title/artist/comment のタグとともに書きます。すべてのストリームはビット単位でそのままコピーします。`--auto-chapters` は測った間とシーンの切れ目からマーカーを提案し、あとで名前を付け直す前提で `Chapter N` と名付けます |
| `grid.py` | `--cols`x`--rows` 個のクリップを 1 つのグリッドに合成します。既定では各セルをレターボックスにし、ファイル名のラベルを付けます（付けないなら `--label none`） |

**Audio**（音声）

| ツール | すること |
|---|---|
| `audio.py` | 3 段階の強さの声のクリーンアップ（`--voice light\|medium\|strong`）、FFT のノイズ除去、型のあるコンプレッサー / リミッター / ゲート、サイドチェインのダッキングつきの音楽ベッド（`--duck-amount/-threshold/-attack/-release`）、ダッキングしない効果音のベッド（`--effects`）、`--stereo-widen`、フェード、5.1 → ステレオ、トラックの差し替え、取り出し（`-o out.wav`）、`--audio-stream N`、音程を変えないテンポの変更（`--tempo`、0.5–2.0 の atempo の段）、サンプル数で正確な長さ（`--length-samples`）、リサンプリング（`--sample-rate`）、番号で選ぶ 1 チャンネル（`--channel N`）。どれも出力から読み戻して確かめます。`--track FILE`（繰り返し可）と `--track-name` / `--track-lang` は、入力の音と各ファイルの音を、名前と言語のタグつきの別々の音声トラックとして `.mov`、`.mkv`、`.mp4` に書きます。それぞれそのままで、出力から読み戻して確かめます |
| `sync.py` | 2 つの収録のずれを音声の相互相関で求め（1 ms、純粋な Python）、クロックのズレを補正し、そろえた映像か音声を出します（音声どうしだけ。口の動きや顔の検出はしません）。3 台目以降のカメラは追加の `more_sources` の位置引数です（`sync.py REF A B ...`）。`second` の位置引数は名前を変えていません |
| `loudness.py` | 2 パスの EBU R128 `loudnorm` で −14 LUFS / −1 dBTP か任意の目標に（範囲は `--lra`）。映像はストリームコピーします。書き出したファイルをもう一度測り、`--tp` を満たすまで再エンコードします（非可逆のエンコーダーは超えることがあるため）。`--measure-only`。`--versions streaming,ebu-r128,broadcast-jp`（または `LUFS/TP` の組）は、1 本のマスターから目標ごとに 1 ファイルを書き、それぞれ書いたあとに測って `versions` に並べます（`output` は null）。`verified` は、すべての版がそれぞれの目標を満たしたときだけです |

**Picture**（映像）

| ツール | すること |
|---|---|
| `caption.py` | フォント、サイズ、色、縁取り、位置を指定して SRT/ASS を焼き込みます。時刻つきのプレーンテキストから SRT を作ります。セーフエリアに収まるように折り返します。`--platform` を付けると届け先自身の左右のセーフゾーンに合わせ、1.17.2 からは焼き込む ASS の左右の余白もそれになります。句を意識した改行（`--wrap phrase\|measured`）と `--max-lines`/`--min-duration`/`--offset`。`--mode mux` は `--srt file:lang` を繰り返し受け取り、言語のタグつきで切り替えられる複数のトラックを 1 ファイルに入れます。ラテン文字以外は文字体系でフォントを選びます（`--lang`）。話し声の大きさか実際の単語の時刻に合わせた、アニメーションと 1 語ずつのカラオケ。`--fit-size` は、文を分ける代わりに、字幕が `--max-lines` に収まるまでサイズを小さくします（1.17.1 から、サイズがプラットフォームの表から来る納品テンプレートの経路では既定で有効）。字幕を渡されたとおりに焼き込んだときは `caption text unchanged` と言います。手元での文字起こしは任意です |
| `overlay.py` | ロゴ、ウォーターマーク、タイトルを、位置、時間の範囲、不透明度、フェードを指定して重ねます。`--platform NAME` はその届け先の UI にかからないようにします。`--video` はピクチャーインピクチャー、`--chromakey` はグリーンバックの合成、`--place` はレイヤーの範囲を選んだ時刻に置きます。`--keep-alpha` は透明なキャンバスやアルファつきのクリップに合成し、結果をアルファつきで書きます。アルファつきの VP9 のレイヤーは透明さを保ちます |
| `graphics.py` | ブランドキットから FFmpeg が描く、ロワーサード、タイトルカード、チャプターのチップ、プログレスバー、カウントダウン、コーナーのバグ、SNS のステッカー、冒頭のフックカード、ミームのキャプション。`--platform NAME` はその届け先のセーフゾーンの内側に収めます。`--text-render` は字形の整形が必要な文字を libass に通し、`--emoji-assets` はカラーの絵文字を合成します。`--keep-alpha` はテンプレートを透明なキャンバスに描き、要素ごとのアルファのレイヤーにします |
| `color.py` | HDR10 / HLG / Dolby Vision → SDR BT.709 のトーンマッピング、DV のレイヤーの除去、3D LUT（.cube）、色のタグの書き換え、型のある一次補正（露出/コントラスト/彩度/ガンマ/ホワイトバランス/リフト・ゲイン/レベル/カーブ）。`--keep-alpha` はアルファつきのクリップをグレーディングしてアルファを残し、フレームごとに確かめます。`--legalize bt709\|ebu-r103`: 4:2:0 への変換のあとで法定範囲に収め、書き出したファイルで測ります |

**Delivery**（納品）

| ツール | すること |
|---|---|
| `export.py` | プリセット `youtube`、`youtube4k`、`reels`、`tiktok`、`shorts`、`linkedin`、`facebook`、`x`、`youtube-hdr`（HEVC Main10、素材の HDR のタグを残す）、`youtube-av1`、`prores`、`dnxhr-lb`/`sq`/`hq`/`hqx`/`444`、アルファつきのマスター `prores4444`/`prores4444xq`/`qtrle`/`vp9-alpha`/`hap-alpha`、`png-sequence`（番号付きの RGBA の PNG とマニフェストを新しいフォルダーに）（アルファを読み戻す）、`key-fill`（スイッチャー用のフィルとキーの組）、`h265`、`gif`、`copy`。HDR を運ぶものと編集用のマスター（`prores`、`dnxhr-*`: 素材のタグを残し、コーデック、プロファイル、ピクセル形式を読み戻す）以外はすべて BT.709 のタグを付けます（BT.601 の行列や RGB の素材は、ラベルの付け替えではなく BT.709 に変換します）。`--normalize` は同じ呼び出しの中でプラットフォームのラウドネスを満たします（`render.py` はプラットフォームのプリセットで既定で有効にします）。`--max-mb MB` は 2 パスのエンコードでファイルをサイズの上限に収め、測ります。`--preset copy --repair` は壊れたファイルを入れ直し（タイムスタンプを作り直し、壊れたパケットを落とす）、前後のエラーの数を数えます |
| `proxy.py` | 後段の AI による分析、プレビュー、編集の判断のための、小さく低ビットレートのプロキシ。`--width`/`--scale` で縮小、プロキシ品質の `--quality`（既定 30）、`--fps`、`--no-audio`。納品用のプリセットではありません |
| `check.py` | YouTube、Shorts、Reels、TikTok、X、LinkedIn、Facebook、放送、ポッドキャストの仕様に対して PASS / WARN / FAIL を出します。書き出しのプリセットやテンプレートと同じ納品の表を使います（ポッドキャストはチャプターマーカーとチャンネル数も報告します）。失敗ごとに直し方を示し、行ごとに `format` / `judgement` の種類を付けます。表のアップロード上限を超える長さやファイルサイズは `basis: guidance` の印つきの WARN です（プラットフォームは上限を変えるので、最新の値はアップロードする人が確かめます）。`--max-duration` / `--max-mb` は呼び出し側自身の上限で、`--platform` を指定したときは FAIL にします（指定しなければ、長さの超過はほかの判断の行と同じく WARN）。`--content` は、黒いフレーム、止まったフレーム、無音、短い音切れ、1 フレームだけの閃光、平らな最初のフレームの行を足します。`--compare REF` は基準との SSIM/PSNR を測り、`--expect-changed SPAN\|none` を付けると、呼び出し側が宣言した区間の外で映像が変わっていたら失敗にします。`--levels bt709\|ebu-r103` は放送の法定範囲の外にある輝度と色差のサンプルを、クリップごと、区間ごとに数え、Y/U/V の最小/最大を出します。`--expect-identity` は、そのファイルが実行で書いたと報告したもの（`output_identity`）かを確かめます |
| `report.py` | 1 ファイルの HTML の納品レポート。前後のシート、メディアの事実、ラウドネス、適合性、実行したコマンド。`--pack` は SNS パックの表を描きます |

**Orchestration**（まとめて動かす）

| ツール | すること |
|---|---|
| `render.py` | 宣言的な `project.json`（クリップ、トランジション、字幕、SNS のステッカー/フック/ミームのグラフィックスや、最終のフレームに合わせたピクチャーインピクチャーやクロマキーの `video` レイヤーを含む重ね合わせ、音楽とステムのレベル、ラウドネス、書き出し、チャプターマーカー、検査）から編集全体を書き出します。`--init`、`--dry-run`、`--stop-after`、`--cache DIR`/`--from STAGE`（変わっていない段を使い回す）。字幕のブロックは大きさの調整の方針（`fit_size`、`min_size`、`fit_size_scope`）を受け取り、実行は字幕の段の数を `caption` として報告します。`--template NAME INPUT` は同梱の納品テンプレートを書き出します（`--template all` は SNS パック全体とその表を書きます）。`--export-timeline edit.fcpxml\|.xml\|.edl\|.otio` (2.1) は書き出す代わりに、カットを Final Cut、DaVinci Resolve、Premiere 用の編集タイムラインとして書きます（`.xml` は Premiere がそのまま読み込める Final Cut Pro 7 XML / XMEML）。クリップ、速度、ディゾルブ、リンクされたクリップ音声、音楽のベッド、チャプターマーカーが引き継がれます。`.xml` では、映像ディゾルブの片側だけに音声がある場合、その音声はクロスフェードされずカットされ、タイムラインの `notes` がそれを報告します。残ったものは `not_exported` が名指しします |
| `batch.py` | 手順のレシピかプロジェクトを、内容のハッシュによるキャッシュつきでフォルダに適用します。`--watch`。`--jobs N` は共通の `--timeout` 1 つの下で複数のファイルを同時に処理します。書き出す手順は `{out}` か自分の `-o`/`--output` を名指しする必要があります。代わりに既定の出力に書く手順は断ります（`step_writes_without_out`） |
| `multicam.py` | 何台のカメラや録音機でも音声でそろえ（ズレ補正つき）、切り替えのリストに沿ってカメラを切り替えます。`--switch energy` は手で作ったリストの代わりに、その瞬間いちばん音の大きいカメラに自動で切り替えます（誰が話しているかの代わりに音のレベルを使います。話者の識別は無いので、話す人それぞれが自分のカメラのマイクに入っている必要があります）。`--min-shot`（ショットの最短の長さ）と `--edl`（CMX の EDL ではなく単純な START-END のカットリストを書きます。Premiere/Resolve 用には `--write-project` のあと `render.py --export-timeline`） |
| `verify.py` | 実機のファイルでツール一式を動かし、手順ごとに PASS / FAIL を報告します |

ツールではないものの、面の一部: `mcp/server.py`（MCP の通信路）と `scripts/_contract.py`（`contract --json`、`doctor`）。全ツールのフラグごとの説明: [references/scripts.md](references/scripts.md)。

<a id="audio-is-a-first-class-input"></a>

## 音声も一人前の入力

WAV、FLAC、MP3、M4A/AAC、OGG、Opus、Matroska の音声（MKA）は、動画と同じコマンドで `probe`、`cut`、`join`、`silence`、`loudness`、`audio`、`sync`、`check --platform podcast` を通ります。エンコードするとき、`.wav` は PCM、`.aif`/`.aiff` と `.caf` は 16 ビットの PCM、`.flac` と `.mka` は FLAC、`.mp3` は MP3、`.m4a` は AAC を書きます。`.mka` へのカットでは、ストリームコピーは元の音声コーデックを残し、`--accurate` は FLAC を書きます。映像つきの Matroska のカットには `.mkv` を使います。`.wma` は `cut.py` と `metadata.py` で WMA の音声のストリームコピーに対応しています。

- **取り出し。** 動画の入力に音声の拡張子を付けると映像を落とします。`audio.py talk.mp4 -o talk.wav`、またはついでにきれいにするなら `--voice -o talk.m4a`（映像より遅れて始まる音はその位置を保ち、前の部分は無音として書きます）。映像をエンコードするツール（と、映像のある素材に対する `metadata.py`）は音声の拡張子を断ります（`output_extension_audio_only`）。`--audio-stream N` でトラックを選び、`probe` が `audio_streams` に並べます。
- **結合。** `join.py intro.wav episode.m4a outro.wav -o full.flac` はすべてのクリップを 1 つのレートとチャンネルのレイアウトにリサンプリングし、端と端でつなぎます（`--transition fade` ならクロスフェードします）。音声と動画の入力を 1 回の結合に混ぜることはできません。
- **サンプル単位で正確な切り出し。** `cut.py talk.wav --start 1.2345 --end 2.3456 --accurate` はサンプル単位で切り、JSON は `precision`（ストリームコピーは `packet`、PCM / FLAC は `sample`、非可逆のエンコーダーが音声をフレームに切り直すときは `codec_frame`、映像は `frame`）と、測った `duration_error_ms` を報告します。`.wav` に圧縮されたパケットが入ることはありません。
- **型のあるダイナミクス。** `audio.py --compress --comp-threshold -20 --comp-ratio 4`、`--limit --limit-ceiling -1`、`--gate --gate-threshold -45`。どのフラグも FFmpeg の `acompressor`、`alimiter`、`agate` の文書化されたオプション 1 つにあたり、ffmpeg を動かす前に範囲を確かめます。呼び出し側からフィルターの文字列は受け取りません。
- **ラウドネス。** ポッドキャストのレベルには `loudness.py talk.wav -I -16 --tp -1.5 -o talk.m4a`。`check.py talk.m4a --platform podcast` は LUFS とトゥルーピークを測り、チャプターマーカーとチャンネル数を報告します。

映像のツール（`fit`、`caption`、`overlay`、`graphics`、`color`、`export`、`look`）は、映像を作り出す代わりに、音声ファイルを「input has no video stream」で断ります。`scenes.py` は音声ファイルを測ります（`audio_only: true`、シーンは 1 つ）。`--beats`、`--audio-peaks`、`--speech`、`--highlights` は音に対して動き、`--sheet` / `--shots` は断ります。
