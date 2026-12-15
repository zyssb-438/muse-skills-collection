# Agent Video Editing Skills: Claude、Codex、Kiro などで使える AI 動画編集・Remotion スキル

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語** | [Español](README.es.md)

[![validate](https://github.com/iamaanahmad/agents-video-editing-skills/actions/workflows/validate.yml/badge.svg)](https://github.com/iamaanahmad/agents-video-editing-skills/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**agents-video-editing-skills** は、AI コーディングエージェント向けのオープンソースの動画編集スキル集です。Claude Code の動画編集スキルとして、また OpenAI Codex、Kiro、GitHub Copilot、Antigravity、Windsurf、Cursor、Gemini CLI、Cline、OpenCode、Zed 向けの AI 動画編集スキルとして使えます。

各スキルはオープン標準の `SKILL.md` フォルダです。1 つのインストーラーで、各エージェントが読み込む場所に配置できます。これにより、エージェントは FFmpeg、Remotion、moviepy、字幕、ナレーション、音声ミックス、画面録画、縦型ショート、プラットフォーム別書き出し、品質チェックの実践的な手順書を手に入れます。

**目次:** [クイックスタート](#クイックスタート) · [スキル一覧](#スキル一覧) · [エージェントごとの読み込み場所](#エージェントごとの読み込み場所) · [FAQ](#faq)

## エージェントに頼めること

- 「最初の 10 秒をカットして、字幕を付け、LinkedIn 用に書き出して。」
- 「この 16:9 の録画を、単語ごとの焼き込み字幕付きの 9:16 ショートにして。」
- 「この台本から、ナレーションに同期した 30 秒の Remotion 解説動画を作って。」
- 「ナレーションの下に BGM を入れて、ラウドネスを -14 LUFS に正規化して。」
- 「自分の Web アプリのスクリプト化されたデモを録画して、無駄な待ち時間を削って。」
- 「送る前にこのレンダリング結果をチェックして。解像度、音声、黒フレームなど。」

## クイックスタート

### npx を使う(クローン不要、Python 不要)

Node.js 18.3 以上が必要です。

```bash
# 使うエージェント向けに、現在のプロジェクトへインストール
npx agents-video-editing-skills --agent claude,kiro,codex --rules

# 先にプレビュー
npx agents-video-editing-skills --agent all --rules --dry-run

# マシン上のすべてのプロジェクト向けにインストール
npx agents-video-editing-skills --agent claude,kiro --scope user

# スキルとエージェントの対象を一覧表示
npx agents-video-editing-skills list
```

### クローンから(Python 3.9+、標準ライブラリのみ)

どちらのインストーラーも同じ `agents.json` を読み、同一のファイルを書き込みます。スキル自体は FFmpeg を使い、一部は Node.js や Python パッケージも使います。必要なものは各スキルに記載されています。

```bash
git clone https://github.com/iamaanahmad/agents-video-editing-skills
cd agents-video-editing-skills

# 書き込まずに、書き込み内容だけ確認
python scripts/install.py --agent claude,kiro,codex --project /path/to/your/project --dry-run

# プロジェクトにインストール(スキル + 指示ファイル)
python scripts/install.py --agent claude,kiro,codex,copilot --rules --project /path/to/your/project

# マシン上のすべてのプロジェクト向けにインストール
python scripts/install.py --agent claude,kiro --scope user

# すべてをシンボリックリンクで、このリポジトリと同期した状態に
python scripts/install.py --agent all --rules --symlink --project /path/to/your/project
```

その後、エージェントを再起動するかウィンドウを再読み込みして、動画のタスクを頼んでください。例: 「`demo.mp4` の最初の 10 秒をカットして、字幕を付け、LinkedIn 用に書き出して。」

Windows PowerShell でも同様です。`python` を使い、パスはスラッシュまたは引用符付きで指定します。例: `--project "C:\work\my-app"`。

インストールの確認: 対象フォルダを見て(例: `.claude/skills/ffmpeg-essentials/SKILL.md` があること)、エージェントを再起動し、動画のタスクを頼んでください。

## スキル一覧

| スキル | 内容 |
|---|---|
| `video-editing-router` | まずここから。ルートと関連スキルを選びます |
| `video-planning` | ブリーフ、台本、シーン一覧、フレーム計算 |
| `ffmpeg-essentials` | トリミング、結合、リサイズ、圧縮、速度変更、フェード、GIF、トラブルシューティング |
| `platform-export` | YouTube、X、LinkedIn、Instagram、TikTok、Web。`export_platforms.py` を同梱 |
| `remotion-programmatic-video` | React コードとしての動画、ナレーション同期のシーン |
| `moviepy-python-video` | Python での合成(moviepy 2.x)、テキストオーバーレイ |
| `captions-subtitles` | Whisper、SRT/ASS、焼き込み字幕、単語ハイライト字幕 |
| `voiceover-tts` | TTS エンジン、シーンごとの音声、間の取り方、クリーンアップ |
| `audio-mixing` | ダッキング、ラウドネス(LUFS)、ノイズ除去、BGM |
| `screen-recording-demos` | Playwright によるスクリプト化録画、仕上げ、同期 |
| `vertical-shorts` | 9:16 へのリフレーム、セーフゾーン、フック |
| `motion-design-craft` | タイミング、イージング、スプリング、視覚的階層、「AI 臭さ」を避けるルール |
| `thumbnails` | フレーム選び、コンタクトシート、テキスト合成 |
| `video-qa` | プローブ、検出器、合格基準。`probe.py` を同梱 |

## エージェントごとの読み込み場所

| エージェント | スキル(プロジェクト) | `--rules` が書き込む指示ファイル |
|---|---|---|
| Claude Code | `.claude/skills/` | `CLAUDE.md` |
| OpenAI Codex | `.agents/skills/` | `AGENTS.md` |
| Kiro | `.kiro/skills/` | `.kiro/steering/video-editing-skills.md` |
| GitHub Copilot | `.github/skills/` | `.github/copilot-instructions.md` |
| Antigravity | `.agents/skills/` | `AGENTS.md`、`GEMINI.md` |
| Windsurf | `.windsurf/skills/` | `.windsurf/rules/video-editing-skills.md` |
| Cursor | `.cursor/skills/` | `AGENTS.md` |
| Gemini CLI | `.gemini/skills/` | `GEMINI.md` |
| Cline | `.cline/skills/` | `AGENTS.md` |
| OpenCode | `.opencode/skills/` | `AGENTS.md` |
| Zed | `.agents/skills/` | `AGENTS.md`(Zed にはスキルフォルダがないため、ルールがそれらを指します) |

ツールのパスは変わることがあります。`python scripts/install.py --list` でインストーラーが使うパスを確認できます。詳細は [docs/compatibility.md](docs/compatibility.md) を参照してください。

## 必要なもの

| ツール | 用途 |
|---|---|
| Python 3.9+ | インストーラー、バリデーター、補助スクリプト(標準ライブラリのみ) |
| FFmpeg と ffprobe | ほとんどのスキル |
| Node.js(現行 LTS) | Remotion |
| `moviepy>=2`、`pillow` | moviepy スキル |
| `openai-whisper` または `faster-whisper` | 字幕スキルでの文字起こし |
| `playwright` | スクリプト化された画面録画 |

スキルは実行前に必要なものを確認し、不足があれば知らせます。

## FAQ

### エージェント向け動画編集スキルとは何ですか?

スキルは `SKILL.md` を含むフォルダで、名前、使うべき場面の説明、手順書が書かれています。エージェントは起動時に名前と説明だけを読み、依頼が合致したときに全文を読み込み、同梱スクリプトは必要なときだけ開きます。動画編集スキルは、エージェントに推測させる代わりに、検証済みの FFmpeg コマンド、レンダリング設定、チェック手順を渡します。

### これ自体が動画を編集するのですか?

いいえ。エージェントに指示を与えるだけで、FFmpeg、Remotion、moviepy、Playwright はあなたのマシン上でエージェントが実行します。このプロジェクトは何もアップロードしません。

### 有料サービスは必要ですか?

いいえ。ナレーションと音楽のスキルには、クラウドの選択肢(ElevenLabs など)とローカルの選択肢(Kokoro、Piper)が載っています。クラウドサービスは任意で、自分の API キーが必要です。

### 別のエージェントやスキルを追加するには?

[docs/compatibility.md](docs/compatibility.md) と [CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。

> スキルファイル(`SKILL.md`)は、エージェントが説明文で正しく照合できるよう、またコマンドを統一するため英語のままです。この翻訳に差異がある場合は、英語版の [README.md](README.md) が優先されます。

## Star History

<a href="https://www.star-history.com/?repos=iamaanahmad%2Fagents-video-editing-skills&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=iamaanahmad/agents-video-editing-skills&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=iamaanahmad/agents-video-editing-skills&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=iamaanahmad/agents-video-editing-skills&type=date&legend=top-left" />
 </picture>
</a>

## コントリビュート

[CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。プルリクエストを出す前に `python scripts/validate.py` を実行してください。スター や Issue は、他の人がこのプロジェクトを見つける助けになります。

## ライセンスとクレジット

MIT.