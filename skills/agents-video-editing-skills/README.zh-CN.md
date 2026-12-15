# Agent Video Editing Skills:适用于 Claude、Codex、Kiro 等的 AI 视频剪辑与 Remotion 技能

[English](README.md) | **简体中文** | [日本語](README.ja.md) | [Español](README.es.md)

[![validate](https://github.com/iamaanahmad/agents-video-editing-skills/actions/workflows/validate.yml/badge.svg)](https://github.com/iamaanahmad/agents-video-editing-skills/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**agents-video-editing-skills** 是一个开源的视频剪辑技能集合,面向 AI 编程智能体。它可作为 Claude Code 的视频剪辑技能,也可用于 OpenAI Codex、Kiro、GitHub Copilot、Antigravity、Windsurf、Cursor、Gemini CLI、Cline、OpenCode 和 Zed。

每个技能都是一个遵循开放标准的 `SKILL.md` 文件夹。一个安装脚本即可把它们放到各个智能体读取技能的位置。之后你的智能体就拥有了 FFmpeg、Remotion、moviepy、字幕、配音、音频混音、屏幕录制、竖屏短视频、平台导出和质量检查的实用操作手册。

**快速跳转:** [快速开始](#快速开始) · [技能列表](#技能列表) · [各智能体读取位置](#各智能体读取位置) · [常见问题](#常见问题)

## 你可以让智能体做什么

- "裁掉前 10 秒,加上字幕,并导出为适合 LinkedIn 的版本。"
- "把这段 16:9 录屏转成 9:16 竖屏短视频,并烧录逐词字幕。"
- "根据这份脚本,制作一个 30 秒的 Remotion 讲解视频,并与配音同步。"
- "在旁白下面混入背景音乐,并把响度标准化到 -14 LUFS。"
- "录制我的网页应用的脚本化演示,并剪掉空白等待时间。"
- "发送前检查这个渲染结果:分辨率、音频、黑帧。"

## 快速开始

### 使用 npx(无需克隆,无需 Python)

需要 Node.js 18.3 或更高版本。

```bash
# 为你使用的智能体安装到当前项目
npx agents-video-editing-skills --agent claude,kiro,codex --rules

# 先预览
npx agents-video-editing-skills --agent all --rules --dry-run

# 为本机所有项目安装
npx agents-video-editing-skills --agent claude,kiro --scope user

# 列出技能和智能体目标
npx agents-video-editing-skills list
```

### 从克隆安装(Python 3.9+,仅标准库)

两种安装器读取同一个 `agents.json`,写入的文件完全相同。技能本身使用 FFmpeg,部分技能还需要 Node.js 或 Python 包,各技能会说明。

```bash
git clone https://github.com/iamaanahmad/agents-video-editing-skills
cd agents-video-editing-skills

# 只查看将要写入的内容,不实际写入
python scripts/install.py --agent claude,kiro,codex --project /path/to/your/project --dry-run

# 安装到项目(技能 + 指令文件)
python scripts/install.py --agent claude,kiro,codex,copilot --rules --project /path/to/your/project

# 为本机所有项目安装
python scripts/install.py --agent claude,kiro --scope user

# 全部安装,并通过符号链接与本仓库保持同步
python scripts/install.py --agent all --rules --symlink --project /path/to/your/project
```

然后重启智能体或重新加载窗口,再提出视频任务,例如:"裁掉 `demo.mp4` 的前 10 秒,加上字幕,并导出为适合 LinkedIn 的版本。"

Windows PowerShell 用法相同,使用 `python`,路径用正斜杠或加引号,例如 `--project "C:\work\my-app"`。

验证安装:查看目标文件夹(例如应存在 `.claude/skills/ffmpeg-essentials/SKILL.md`),重启智能体,然后提出一个视频任务。

## 技能列表

| 技能 | 内容 |
|---|---|
| `video-editing-router` | 从这里开始。选择路线和配套技能 |
| `video-planning` | 需求简介、脚本、分镜列表、帧数计算 |
| `ffmpeg-essentials` | 裁剪、拼接、缩放、压缩、变速、淡入淡出、GIF、故障排查 |
| `platform-export` | YouTube、X、LinkedIn、Instagram、TikTok、网页。附带 `export_platforms.py` |
| `remotion-programmatic-video` | 用 React 代码生成视频,与旁白同步的场景 |
| `moviepy-python-video` | Python 合成(moviepy 2.x)、文字叠加 |
| `captions-subtitles` | Whisper、SRT/ASS、烧录字幕和逐词高亮字幕 |
| `voiceover-tts` | TTS 引擎、逐场景音频、节奏、清理 |
| `audio-mixing` | 闪避、响度(LUFS)、降噪、配乐 |
| `screen-recording-demos` | Playwright 脚本化录屏、润色、同步 |
| `vertical-shorts` | 9:16 重构画面、安全区、开场钩子 |
| `motion-design-craft` | 时间、缓动、弹簧、层级,以及避免"AI 味"的规则 |
| `thumbnails` | 选帧、联系表、文字合成 |
| `video-qa` | 探测、检测器、通过标准。附带 `probe.py` |

## 各智能体读取位置

| 智能体 | 技能目录(项目级) | `--rules` 写入的指令文件 |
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
| Zed | `.agents/skills/` | `AGENTS.md`(Zed 没有技能文件夹,规则文件会指向它们) |

各工具的路径可能变化。`python scripts/install.py --list` 会显示安装器实际使用的路径。详见 [docs/compatibility.md](docs/compatibility.md)。

## 依赖

| 工具 | 用途 |
|---|---|
| Python 3.9+ | 安装器、校验器、辅助脚本(仅标准库) |
| FFmpeg 和 ffprobe | 大多数技能 |
| Node.js(当前 LTS) | Remotion |
| `moviepy>=2`、`pillow` | moviepy 技能 |
| `openai-whisper` 或 `faster-whisper` | 字幕技能中的语音转写 |
| `playwright` | 脚本化录屏 |

技能会在运行前检查所需工具并给出提示。

## 常见问题

### 什么是智能体视频剪辑技能?

技能是一个包含 `SKILL.md` 的文件夹:名称、使用场景描述,以及分步操作手册。智能体启动时只读取名称和描述,当你的请求匹配时才加载完整说明,仅在需要时才打开附带脚本。视频剪辑技能为智能体提供经过验证的 FFmpeg 命令、渲染设置和检查步骤,而不是让它去猜。

### 它会自己剪辑视频吗?

不会。它只是指导你的智能体,由智能体在你的机器上运行 FFmpeg、Remotion、moviepy 或 Playwright。本项目不会上传任何内容。

### 是否涉及付费服务?

不涉及。配音和音乐技能会列出云端选项(如 ElevenLabs)和本地选项(Kokoro、Piper)。云服务是可选的,需要你自己的 API 密钥。

### 如何添加其他智能体或技能?

参见 [docs/compatibility.md](docs/compatibility.md) 和 [CONTRIBUTING.md](CONTRIBUTING.md)。

> 技能文件(`SKILL.md`)保持英文,以便智能体准确匹配技能描述,命令也保持一致。本翻译以英文版 [README.md](README.md) 为准。

## Star History

<a href="https://www.star-history.com/?repos=iamaanahmad%2Fagents-video-editing-skills&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=iamaanahmad/agents-video-editing-skills&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=iamaanahmad/agents-video-editing-skills&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=iamaanahmad/agents-video-editing-skills&type=date&legend=top-left" />
 </picture>
</a>

## 参与贡献

参见 [CONTRIBUTING.md](CONTRIBUTING.md)。提交 Pull Request 前请运行 `python scripts/validate.py`。Star 和 Issue 能帮助更多人发现这个项目。

## 许可证与致谢

MIT.