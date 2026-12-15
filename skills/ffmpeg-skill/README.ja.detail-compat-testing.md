# 互換性と実映像テストの詳細

[README.ja.md](README.ja.md) の詳細です。この範囲の正確な仕様・数値・手順が必要なときだけ開いてください。英語版 [README.md](README.md) が正で、こちらと食い違う場合は英語版に従います。

<a id="ffmpeg-compatibility"></a>

## FFmpeg との互換性

ツールには FFmpeg 6.1 以上と Python 3.10 以上（標準ライブラリだけ）が必要です。3.0.0 で FFmpeg 5.x と Python 3.9 の対応をやめました。どのツールも、バージョンが 6.1 より古いと読める `ffmpeg`/`ffprobe` を断り（`kind: missing_tool`、`error.reason: ffmpeg_unsupported`。バージョンがリリース番号でない git のビルドは断りません）、`doctor` は対応外の FFmpeg や Python を `unsupported` に並べて `ok: false` にします。CI がプルリクエストごとに実際に動かしているのは、FFmpeg 6.1（Ubuntu 24.04 の apt）、7.1（Debian trixie の apt）、8.x（macOS の Homebrew）、9.x（Windows の gyan.dev）、8.0.1（Ubuntu 26.04 の apt）で、Python は 3.10 と 3.13（対応範囲の両端）です。機能のパーサーは、次のビルドの一覧に対して動かしてあります。

| FFmpeg | `-filters` の行の並び | 出どころ |
|---|---|---|
| 6.1.1 | フラグが 3 文字: `..C acompressor A->A` | Ubuntu 24.04 の apt、取得したもの |
| 7.1.x | 6.x と同じ | CI のコンテナの Debian trixie の apt（と tests/ の作った試験データ） |
| 8.1.2 | フラグが 2 文字: `TS aap AA->A`、3 文字の凡例、`------` の区切り | macOS の CI ランナーの Homebrew、取得したもの |
| 9.0.1 | 8.x と同じ、CRLF | Windows の CI ランナーの gyan.dev のビルド、取得したもの |

FFmpeg 8 は `ffmpeg -filters` のフラグの列を短くしました。古い幅に合わせたパーサーは FFmpeg 8 では何にも一致せず、「何も一致しない」を「何も入っていない」と読めば、すべてのフィルターを無いと報告します。0.9.0 が macOS と Windows でしたのがそれです。0.9.1 からは行を入出力の指定（`A->A`、`AA->A`、`|->V`、`N->N`）で見分けるので、フラグの幅、凡例、区切りは関係なく、それでも読めない一覧は `missing` ではなく `unknown` になります。取得した一覧は出どころとともに [tests/fixtures/](tests/fixtures/README.md) にあり、CI は各ランナーの一覧と `doctor --json` を成果物としてアップロードするので、新しい並びは問題になる前に見えます。

<a id="tested-on-real-footage"></a>

## 実際の映像でのテスト

**何をどこでテストしているか。** 契約とテスト一式（`tests/test_contract.py`、
`tests/test_all.py`。これはツールのグループごとに 1 つのモジュール、`test_analysis.py`、
`test_editing.py`、`test_audio.py`、`test_picture.py`、`test_delivery.py`、
`test_orchestration.py`、`test_accel.py`、`test_asr.py`、`test_cut_copy.py` を、`tests/_fixtures.py` の共通の映像の上でまとめます）は、プルリクエストごとに Linux、macOS、Windows で動きます。ただし [Development（英語）](README.md#development) に挙げた、POSIX のシムを使う一部のテストを除きます。実機のメディアのコーパス
（`tests/corpus.py`）は Linux と macOS で動かしました。コーパス全体を Windows ではまだ動かしておらず、メンテナー以外の人によるインストールもそこではまだ再現されていません。[issue #143](https://github.com/kajisho5/ffmpeg-skill/issues/143) が両方を追っています。下の数字は、すべての OS のすべての種類のファイルについての主張ではなく、Linux（と、書いてあるところでは macOS）で測ったものとして読んでください。

| 結果 | 測定 |
|---|---|
| **92 / 92** | 10 ファイルの実機のコーパス（GoPro、DJI、Dolby Vision を含む iPhone、Android の画面録画、HDR10、24p、Tears of Steel）での検証の手順、0.8.0、手元の ffmpeg 6.1 |
| **40 / 40 が 10 ms 以内** | `sync.py` のずれの検出。実際の会話と音楽で、±30 秒のずれに音量、ノイズ、EQ の変化を加え、120 秒の窓（最大の誤差 1.1 ms）。60 秒の厳しい窓では 95 % が 10 ms 以内で、5 つの外れのうち 4 つは確からしさで印が付きました（3.8.8 以前の確からしさ。2 位の候補の扱いが変わってからは測り直していません） |
| **見逃した間は 0** | `silence.py`、間がわかっている 20 のケース、残った無音は 1 ms 以下 |
| **F1 0.97** | `scenes.py`、1 テイクどうしの間の 53 のハードカット、既定のしきい値で適合率 0.95、再現率 1.00 |
| **サンプル単位で正確** | WAV、FLAC（44.1 kHz）、AAC → WAV での `cut.py --accurate`。WAV のストリームコピーは 2 ms 以内。AAC の出力はエンコーダーの前置きの +21 ms で、`codec_frame` として報告します（0.9.1） |
| **72 / 72** | 24 のプロンプト（英語の編集 12、日本語 8、断らなければならないもの 4）を 3 回ずつ、独立したモデルが採点したエージェントの実行: 振り分け、正直な断り、利用者の言語が 72/72、報告の形が 71/72、映像が変わったときの目での確認が 24/24（0.8.4） |

エージェントの評価の版ごとの記録（0.9.1 から 1.18.3 までの各回の行）は、英語版の [README.md](README.md#tested-on-real-footage) の同じ表にあります。数字と注記が多く、版ごとに英語の評価の結果のファイル（`evals/results/`）を指しているので、訳さずに英語のままにしています。

```bash
python3 tests/corpus.py --fetch --verify     # 約 1.4 GB をダウンロードしてから検証（4K では遅い）
python3 tests/bench_sync.py --cases 100
python3 tests/bench_silence.py
python3 tests/bench_scenes.py
```

ベンチマークは `tests/bench_*.py`、エージェントの評価は [evals/](evals/)、回ごとの結果は `evals/results/` にあります。同じ依頼をスキルありとなしで、モデルとリリースごとに比べた結果は [ベンチマークのページ](docs/benchmark.md) にあり、`benchmarks/results/` から作ります（`python3 benchmarks/run.py MODEL --arm skill|raw`）。

<a id="captions-on-a-phone-capture-and-a-2997-control"></a>

### スマートフォンで撮った素材と 29.97 の対照での字幕

`tests/caption_delivery.py`（#729）は、始まり近く、中ほど、終わり近くに 3 つのキューを置いたクリップで `cut.py --accurate`、`caption.py --mode mux`、`export.py --preset copy` を動かし、納品したキューを 1 つずつ頼んだものと比べます。開始が納品のフレーム 1 つ以内か、画面に初めて出るフレームが 1 フレームより遅れないか、終わりが `--min-duration` の与えた終わりと合うかです。素材の出どころと ffprobe のパケットの時刻、各段階のサンプルレート、カットが選んだ CFR の格子、納品の長さを記録します。自分で作る 30000/1001 の CFR の対照を必ず動かします。[その報告](docs/caption-delivery/cfr-30000-1001-control.md)（600 秒、FFmpeg 6.1.1）は合格で、0.4 秒の最後のキューは既定の最小値で 1 秒に延びています。このリポジトリにスマートフォンの映像は入っていません。自分の素材を確かめるには、ファイルを置いたまま次を実行します。

```bash
python3 tests/caption_delivery.py ~/Movies/IMG_0001.MOV --report-dir ~/caption-report
# or: FFMPEG_SKILL_PHONE_CAPTURE=~/Movies/IMG_0001.MOV python3 tests/caption_delivery.py --report-dir ~/caption-report
```

素材は読むだけです。カットしたもの、字幕を付けたもの、納品したものは一時フォルダに置き、あとで消します（`--work DIR` なら残します）。確認が 1 つでも失敗すれば終了コードは 1 です。報告はファイルの名前と、メーカー、機種、ソフトウェアのタグを示します（場所は示しません）。共有する前に読んでください。実際の VFR のスマートフォンの素材は、まだここでは動かしていません。

<a id="a-one-hour-recording"></a>

### 1 時間の収録

2.17.0（2026-10-25）で、60 分の 1080p30 の H.264 のファイル 1 本（4.3 GB、AAC モノラル 48 kHz、
合成した `testsrc2` の映像とトーン）で測りました。マシンは 2.1 GHz の 4 vCPU の Xeon、FFmpeg
6.1.1、Linux で、各ツールを単独で動かしました。分析の行は 1 時間全体を読みます
（`silence.py`、`scenes.py`、`check.py` は 3600 秒と報告します）。編集と書き出しの行は、そこからストリームコピーで切り出した 10 分の区間を使い、最後の行は 1 時間全体です。

| 手順 | 実時間 | 注記 |
|---|---|---|
| `probe.py` | 0.3 秒 | |
| `silence.py --list` | 14 秒 | 音声のデコード 1 回 |
| `loudness.py --measure-only` | 66 秒 | |
| `look.py`（コンタクトシート） | 97 秒 | |
| `scenes.py` | 241 秒 | |
| `check.py --platform youtube --content` | 308 秒 | 行は `dropouts` も含め、1 時間全体を対象にします |
| `cut.py`、10 分のストリームコピーの区間 | 2.4–4.4 秒 | 再エンコードなし |
| `join.py`、10 分の区間 2 つ | 624 秒 | `join.py` はクロスフェードとそろえのために既定で再エンコードします（合っているクリップには `--copy` でしません） |
| `export.py --preset youtube`、10 分の区間 | 514 秒 | 既定の `medium` のプリセットで実時間のおよそ 1.2 倍 |
| `export.py --preset youtube --fast`、同じ区間 | 162 秒 | `veryfast` で実時間のおよそ 3.7 倍 |
| `export.py --preset youtube`、1 時間全体 | 1802 秒で強制終了 | 既定の 1800 秒の `--timeout` で `kind: timeout`（下記） |

**1 時間全体の再エンコードは、既定の `--timeout` に収まりません。** 上限は ffmpeg の呼び出し 1 回あたり
1800 秒です。このマシンでは、1 時間全体への `export.py --preset youtube` は 1802 秒で `kind: timeout`（終了コード 124）として終了させられ、何も書かれませんでした。10 分の区間の速さなら約 50 分かかったはずです。1 時間全体の `join.py` は上限ぎりぎりになるでしょう。エラーメッセージは直し方を名指しします。長いマスターには `--timeout 0`（上限なし）かもっと大きな値、または `--fast` を渡します。`--fast` は測った速さで 1 時間をおよそ 16 分で処理します。分析のツールとストリームコピーのカットは上限よりずっと下です。

<a id="plan-a-long-edit-or-batch"></a>

### 長い編集や一括処理を計画する

1. マスターを調べ、見直し用の軽いコピーを 1 つ作ります。
   `python3 scripts/proxy.py master.mp4 --width 640 -o review.mp4`。
   最終のカットにはマスターを使い、選んだ境界はマスターのタイムラインで確かめます。
2. ファイル全体の分析は一度だけ行い、結果を保存します。たとえば
   `python3 scripts/silence.py master.mp4 --list --json > silence.json` は、
   見直す区間を並べます。選んだ区間を `cut.py --segments` に渡します。納品が選んだ素材だけを使うなら、
   組み直し、字幕、効果の前に切り詰めます。
3. 代表的な区間を最終の解像度、コーデック、品質で時間を測り、書き出しのタイムアウトを決めます。ツールとその FFmpeg の子プロセス全体のピークのメモリーを見てください。一括処理では `--jobs 1` から始め、同じサンプルで処理量が上がり、ワークステーションのメモリーに余裕があるときだけ `--jobs 2` に上げます。同時に動くエンコードはそれぞれ自分のデコーダー、フィルターのバッファー、エンコーダーのスレッドを持ちます。並列の一括処理は、項目全体で 1 つのタイムアウトを分け合います。
