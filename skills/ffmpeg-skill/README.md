# ffmpeg-skill

**Give your coding agent a video editor.** Claude Code, Cursor, Codex or any
MCP client edits your footage with local FFmpeg, then checks its own output.
No cloud, no API keys, Python standard library only.

[Website](https://kajisho5.github.io/ffmpeg-skill/) ·
[Use cases](docs/use-cases/README.md) ·
[Demos](docs/demos.md) ·
[npm](https://www.npmjs.com/package/ffmpeg-skill) ·
<a href="README.ja.md">日本語</a> ·
[What you install and what it touches](SECURITY.md#what-you-install-and-what-it-touches)

<p align="center">
  <a href="https://kajisho5.github.io/ffmpeg-skill/"><img src="brand/og.png" width="720" alt="ffmpeg-skill v4: Edit. Measure. Ship. 41 local FFmpeg tools, 12 stable; your agent does the work. A card shows final.mp4 measured: 59.98 s, 1080x1920, 30 fps, -14.0 LUFS, verified."></a>
</p>

Short guide: [SKILL.md](SKILL.md) is the per-session workflow,
[references/scripts.md](references/scripts.md) every flag,
[docs/contract.md](docs/contract.md) the contract, and the long-form detail
is in the Detail Files at the end.

Use cases, end to end:
<a href="docs/use-cases/vertical-short.md">a vertical short with captions</a> ·
<a href="docs/use-cases/audiogram.md">a podcast as an audiogram</a> ·
<a href="docs/use-cases/phone-clip.md">cleaning a phone clip</a> ·
<a href="docs/use-cases/cut-down.md">a cut-down of a long recording</a> ·
<a href="docs/use-cases/platforms.md">one master, several platforms</a> ·
<a href="docs/use-cases/two-cameras.md">a talk from two cameras</a>

### Review page

Ask your agent for the review page, or run
`npx ffmpeg-skill review project.json --result run.json`: one local HTML
file with sources, steps and checks, the result in a phone frame with the
platform safe area, and a timeline. Pick a clip or caption, write what
should change, copy the instruction it builds back. Nothing is uploaded;
English, Japanese, Korean and Chinese.

## What it does

It teaches the agent a fixed workflow (probe → edit losslessly where possible
→ check → verify) and ships **41 tools** that do the actual work with
`ffmpeg` / `ffprobe`: cut, join, silence removal, fit to duration and aspect,
captions and karaoke, overlays and motion graphics, HDR → SDR and LUTs, audio
clean-up and typed dynamics, sync with drift correction, multicam, loudness,
delivery checks, whole-edit project rendering, batch folders. If `ffmpeg`
and `python3` are on your PATH, it works offline, on footage you would rather
not upload.

The rules it keeps:

- **Real files first.** Every job starts with `probe.py`; decisions come from
  measured duration, fps (VFR detection), resolution, rotation, bit depth,
  HDR incl. Dolby Vision, colour tags and audio streams, not the file name.
- **Protect sources.** An output matching a declared input is refused;
  replacing an existing output takes `--overwrite`. Outputs default to
  `<input>_<operation>.<ext>` (a `batch --watch` job may replace its own
  unchanged earlier delivery).
- **Typed tools only.** Named options (`--aspect 9:16`, `--fit pad`); the
  tool builds the command and filter graph. No caller filter graph, `-vf`
  string or shell. A missing option means running FFmpeg outside the skill,
  or an issue to add it as a typed flag.
- **Lossless when possible.** `cut.py`/`loudness.py` stream-copy what they
  need not touch; re-encode only for frame-accurate cuts, filters, format
  changes or a distant keyframe (`join.py` re-encodes to crossfade/conform;
  `--copy --transition none` copies matching clips).
- **Plan, then verify.** Every tool takes `--dry-run`, `--plan FILE`
  (fingerprinted; `render.py FILE` refuses changed inputs), `--json`,
  `--fast`, `--progress`, `--timeout`, `--overwrite`. Output is re-probed;
  changed picture gets a `look.py` sheet the agent inspects. Reports are
  `Done:` or `Failed:`; partial is `Done:` plus the shortfall in `Notes:`.
- **The caller decides.** Standalone it is just a local engine; in
  [kajisho5](https://github.com/kajisho5)'s ecosystem it is the *hands*,
  reporting structured JSON. It does not choose cuts, approve deliverables,
  pick highlights or write captions (cue text is burned as written). No
  face/product/subject detection or tracking; `look.py` renders a PNG and
  the calling agent's vision inspects it.

Position paper (scores this skill only partially conformant): Kajiyama
(2026), https://doi.org/10.5281/zenodo.23720216

## Quick start

```bash
npx ffmpeg-skill setup
```

`setup` installs the skill for every agent found (`~/.claude`, `~/.cursor`,
`~/.codex`, `~/.agents`; Claude Code if none), installs FFmpeg when it does
not run (`brew install ffmpeg-full`, `winget install --id Gyan.FFmpeg -e`,
`sudo apt-get install -y ffmpeg`, printed first; `--no-ffmpeg` never runs a
package manager), and ends with `doctor`, returning its exit status. Needs
Node 16+ and Python 3.10+, installs neither. Step by step:
`npx ffmpeg-skill` (Cursor `--cursor`, Codex `--codex`, all `--all`), then
`npx ffmpeg-skill doctor` and `npx ffmpeg-skill contract --json`. Installed
copies do not auto-update; re-run to refresh.

`doctor`'s `ok` is false if anything *some* tool requires is missing, even
when most tools run; `doctor --json`'s `tools` gives the per-tool `usable`.

Then ask your agent: "Take `interview.mp4`, keep 0:45–1:20 and 5:00–5:25,
make a 60-second Reel." It runs probe, cut, fit, export, check and look, and
reports measured duration, size, fps and audio with the sheet it inspected.
Tools also run standalone (`S=~/.claude/skills/ffmpeg-skill/scripts`;
`python3 $S/probe.py input.mp4 --compact`). On Windows Git Bash, `python3`
may be `python`/`py` for a python.org install; installer and doctor handle it.

Platform delivery is one command:
`python3 $S/render.py talk.mp4 --template tiktok --cues cues.txt`.
Templates: `tiktok`, `reels`, `shorts`, `youtube-shorts`, `youtube`, `x`,
`linkedin`, `facebook`, `podcast`, `audiogram` — crop, UI-safe captions,
loudness, export preset, check on the written file. `--template all` renders
the seven video destinations plus a `<name>_pack.md` table. Aliases work
(`youtube-shorts` = `shorts`, `ig` = `reels`, `twitter` = `x`, `fb` = `facebook`).

## Tools

41 public tools, Python 3.10+ standard library, each with `--help`,
`--dry-run`, `--json`, `--plan FILE`, non-zero exit and a stderr reason on
failure; `--json-brief` is the same result at roughly a third of the bytes.
Re-encoding tools except `export.py`/`render.py`/`batch.py` take
`--codec h264|hevc|av1|prores`, `--quality N`, `--hw`/`--no-hw`. One tool per
job, each measuring its own promise afterwards; an unreadable value fails as
`not_measured`. Full descriptions: tools detail file and
[references/scripts.md](references/scripts.md).

**Analysis and inspection**

| Tool | What it does |
|---|---|
| `probe.py` | Duration, fps + VFR, resolution, codecs, bit depth, HDR incl. Dolby Vision |
| `scenes.py` | Scene changes, beats, audio peaks, highlight proposals by measured proxy |
| `look.py` | Contact sheet, single frames, side-by-side comparison as PNG |

**Editing**

| Tool | What it does |
|---|---|
| `cut.py` | In/out and multi-segment cuts, stream copy first, `--accurate` frame-exact |
| `fit.py` | Fit to duration, aspect (pad/crop/blurred fill) or exact size |
| `silence.py` | Detect and remove dead air with a margin |
| `join.py` | Concatenate clips, xfade transitions, normalise size/fps/audio |
| `cropdetect.py` | Measure black bars and report the rectangle that removes them |
| `deinterlace.py` | Deinterlace interlaced source (`yadif`) |
| `denoise.py` | Reduce video noise/grain (`hqdn3d`) |
| `redact.py` | Blur, pixelate or `delogo` a given rectangle for the whole clip |
| `sphere.py` | Flat viewport from a 360 video at the yaw/pitch/roll you give |
| `straighten.py` | Rotate by an arbitrary angle for horizon correction |
| `insert.py` | Still image to a silent fixed-duration clip, optional Ken Burns |
| `background.py` | Solid or gradient clip at exact size/duration |
| `reverse.py` | Reverse playback, video and audio |
| `stabilize.py` | Two-pass motion stabilisation (`vidstab`) |
| `sequence.py` | Numbered or glob-matched stills into a video |
| `waveform.py` | Audio as a waveform/spectrum video, a cut-time PNG, or an audiogram over a still |
| `freeze.py` | Hold a frame for N seconds |
| `pad.py` | Black/silent padding at the start and/or end of the timeline |
| `speedramp.py` | Different constant speeds across segments of a clip |
| `loop.py` | Repeat a clip N times or to a duration |
| `broll.py` | Cut away to B-roll over the A-roll for a window and come back |
| `metadata.py` | Chapter markers and tags, streams copied |
| `grid.py` | Composite clips into a labelled grid |

**Audio**

| Tool | What it does |
|---|---|
| `audio.py` | Voice clean-up, FFT denoise, typed dynamics and EQ, ducked music/effects beds |
| `loudness.py` | Two-pass EBU R128 `loudnorm`, re-measured until true peak is met |
| `sync.py` | Offset between recordings by audio cross-correlation, clock-drift correction |

**Picture**

| Tool | What it does |
|---|---|
| `caption.py` | Burn or mux SRT/ASS, phrase-aware wrap, platform safe area, fit-size |
| `graphics.py` | Lower-thirds, title cards, progress bars, countdowns, stickers, hook and meme captions |
| `overlay.py` | Logos, watermarks, titles, picture-in-picture, chromakey, placed layers |
| `color.py` | HDR10/HLG/Dolby Vision → SDR tone mapping, LUTs, typed correction |

**Delivery**

| Tool | What it does |
|---|---|
| `export.py` | Platform and master presets (HDR, AV1, ProRes/DNxHR, alpha masters) |
| `check.py` | PASS/WARN/FAIL against platform specs, content checks, SSIM/PSNR compare |
| `proxy.py` | Small low-bitrate proxy for downstream analysis or review |
| `report.py` | Single-file HTML delivery report |

**Orchestration**

| Tool | What it does |
|---|---|
| `render.py` | Whole edit from a declarative `project.json`; templates; cache; timeline export (`.fcpxml`/`.xml`/`.edl`/`.otio`) — in `.xml`, when only one side of a picture dissolve has sound, that sound is cut rather than crossfaded and timeline `notes` says so |
| `batch.py` | Apply a recipe or project to a folder, content-hash cache, `--watch`, `--jobs N` |
| `multicam.py` | Align cameras/recorders by audio with drift correction and cut between them |
| `verify.py` | Run the toolchain on real device files, PASS/FAIL per step |

Also on the surface: `mcp/server.py`, `scripts/_contract.py` (`contract --json`, `doctor`).

An agent does not read 41 schemas. Over MCP, `tools/list` advertises the core
12 (bold below); the other 29 are called by name through `tools/call`, and
`FFMPEG_SKILL_MCP_FULL=1` lists all 41.

<!-- why42:start -->
| Group | MCP default / all | Tools |
|---|---|---|
| Analysis and inspection | 2 / 3 | **probe**, **look**, scenes |
| Editing | 3 / 23 | **cut**, **fit**, **silence**, join, cropdetect, deinterlace, denoise, redact, sphere, straighten, insert, background, reverse, stabilize, sequence, waveform, freeze, pad, speedramp, loop, broll, metadata, grid |
| Audio | 2 / 3 | **audio**, **loudness**, sync |
| Picture | 2 / 4 | **caption**, **graphics**, overlay, color |
| Delivery | 2 / 4 | **export**, **check**, proxy, report |
| Orchestration | 1 / 4 | **render**, batch, multicam, verify |
| **Total** | **12 / 41** | |
<!-- why42:end -->

Audio is a first-class input (WAV, FLAC, MP3, M4A/AAC, OGG, Opus, MKA) for
`probe`, `cut`, `join`, `silence`, `loudness`, `audio`, `sync` and
`check --platform podcast`; an audio extension on video drops the picture,
and picture tools refuse audio with "input has no video stream". Speech
captions/filler (`--transcribe`) need a local engine installed separately
(`pip install faster-whisper` is simplest; models may download once, audio
never leaves the machine, no engine = refusal with install lines, an
existing transcript works instead).

## Built for agents

**SPEC** (Self-Producing Execution Contract): each tool's `input_schema` is
derived at run time from the `argparse` parser defining its CLI, never
hand-authored; CI fails if contract, SKILL.md, MCP definitions or docs drift.
`contract --json` (`--tool NAME` for one entry) describes all 41 tools and
the `crop` alias: schemas, role, FFmpeg capabilities, dry-run, verification,
`mutates_input: false`, stability (12 `stable`, 29 `beta`).

The MCP server has no tool table; `tools/list` comes from the contract.
`FFMPEG_SKILL_ROOTS` refuses paths outside named
directories. `doctor` reports this build's encoders/filters/bsfs before a job
fails inside ffmpeg; an unreadable listing is `unknown`, never `missing` or
silently `available`. It also reports fonts per writing system, compiled-in
GPU encoders, and `ffmpeg_security` (dated CVE table, advice only). The usage
record is off unless `FFMPEG_SKILL_USAGE_LOG` is set, and records no paths or
argument values.

## Gotchas

Short list; full reasoning in the gotchas detail file and [SKILL.md](SKILL.md).

- **VFR** (phone/screen recordings) is flagged by `probe.py`; re-encodes
  conform to constant rate, unsafe copy-cuts switch to frame-accurate.
  Lossless cuts snap to keyframes (re-encode past 0.5 s); `--accurate` is
  frame-exact, `--smart` re-encodes only partial GOPs (H.264).
- **HDR stays HDR**; convert deliberately with `color.py --to-sdr` (needs
  `zscale`, absent from plain Homebrew `ffmpeg`), set `--peak` to the
  mastering brightness, and compare frames — tone mapping is a judgement.
- **Loudness:** −14 LUFS / −1 dBTP social/YouTube, `-I -16 --tp -1.5`
  podcasts, `-I -23` broadcast. At −40 LUFS or below it is room tone.
- **Frame first, text second:** reframe, then caption. 16:9→9:16 crop drops
  70 % of the width; check the sheet, use `--crop-x`/`--crop-y` or blurred
  pad. No face/subject auto-tracking.
- **Captions are never rewritten to fit:** phrase-aware wrap, `--fit-size`,
  font by script (no covering font = failure, not boxes). Burned-in text
  fills only a known fixed rectangle (`redact.py --mode delogo`), a border
  blend, not inpainting.
- **No silence found?** Default −35 dBFS; the tool prints the `--threshold`
  that finds the quietest pause — check `--list` first. Filler and beat cuts
  refuse without measured timings or a measurable pulse.
- **Alpha only when asked** (`--keep-alpha`/`--drop-alpha`); default opaque
  H.264, lost alpha reported unverified. **GPU is opt-in** (VideoToolbox on
  Apple Silicon, NVENC off macOS for SDR; automatic only on LGPL builds
  without `libx264`/`libx265`). QSV/VAAPI/AMF are reported, never used.
- **`verified` is what can be measured.** Content, framing, legibility,
  grade, mix balance and lip sync sit in `unverified` — look and listen.
  Recorded `--json` `commands` are shell-quoted and rerunnable, except a
  line that names a file the tool wrote for the run and removed when it exited.
- **Long masters:** default `--timeout` is 1800 s per ffmpeg call and an
  hour-long 1080p re-encode can pass it; use `--timeout 0`, larger, or
  `--fast`. Long chains belong in a `render.py` project.

## Compatibility and requirements

- FFmpeg 6.1+ (3.0.0 removed 5.x; an older build is refused). CI exercises
  6.1, 7.1, 8 and 9.
- Python 3.10+, standard library only (3.0.0 removed 3.9). Python 3.10 is
  deprecated since 4.38.0: 5.0.0 requires 3.11+.
- Node 16+ only for the `npx` installer.

`doctor` lists required components (`libx264`, `aac`, `drawtext`,
`subtitles`, `loudnorm`, `xfade`, …; `libvidstab` only for `stabilize.py`).
apt and gyan.dev builds carry all; some Homebrew bottles lack
`libass`/`libfreetype`/`libzimg`. macOS `ffmpeg-full` is keg-only and the
skill auto-uses it over the lean formula, or:
`export PATH="$(brew --prefix ffmpeg-full)/bin:$PATH"`. Windows:
`winget install Gyan.FFmpeg`. Real-footage measurements are in the
compat-testing detail file (Linux, and macOS where stated).

## Install and stability

Routes: npm (`npx ffmpeg-skill`, with `--cursor` / `--codex` / `--all` /
`--project` / `--dir` / `--uninstall`), Claude Code and Codex plugins,
Gemini CLI extension, MCP server (`npx -y ffmpeg-skill mcp`), MCP Registry,
and pinned GitHub releases. For example:

```bash
/plugin install ffmpeg-skill --marketplace kajisho5/ffmpeg-skill   # Claude Code 2.1.275+
claude plugin marketplace add kajisho5/ffmpeg-skill --sparse .claude-plugin
claude plugin install ffmpeg-skill@ffmpeg-skill
codex plugin marketplace add kajisho5/ffmpeg-skill --sparse .claude-plugin
codex plugin add ffmpeg-skill@ffmpeg-skill
gemini extensions install https://github.com/kajisho5/ffmpeg-skill
```

Per-route commands, updating and uninstalling, troubleshooting an installed
copy, and development are in the install detail file. Without Node, copy
`SKILL.md`, `package.json`, `LICENSE`, `scripts/`, `templates/`, `mcp/`,
`references/` and `docs/contract.md` into your agent's skills directory; do
not copy the rest of `docs/`.

4.x splits the promise by tool: the 12 core tools keep every tool name, CLI
argument, JSON output key and exit code working until 5.0; the other 29 may
change after one minor of notice in `deprecated`. See
[docs/contract.md#stability-guarantee-4x](docs/contract.md#stability-guarantee-4x)
and [what 4.0 changed](docs/contract.md#what-40-changed). Pin a tagged
version, not `main`; changes are in [CHANGELOG.md](CHANGELOG.md).

## Docs

[Use cases](docs/use-cases/README.md) ·
[README.ja.md](README.ja.md) ·
[SKILL.md](SKILL.md) (agent workflow) ·
[references/scripts.md](references/scripts.md) (flags, verdict thresholds) ·
[docs/contract.md](docs/contract.md) ·
[examples/README.md](examples/README.md) ·
[docs/design-decisions.md](docs/design-decisions.md) (read before filing a bug) ·
[CONTRIBUTING.md](CONTRIBUTING.md) ·
[SECURITY.md](SECURITY.md) / [PRIVACY.md](PRIVACY.md) ·
[CHANGELOG.md](CHANGELOG.md). Support via
[GitHub Sponsors](https://github.com/sponsors/kajisho5); issues and PRs welcome.

## License

[MIT](LICENSE). ffmpeg-skill runs your FFmpeg build as a separate
executable, and FFmpeg has its own license: builds with GPL components such
as libx264, libx265 or libvidstab use GPL terms, and `--enable-nonfree`
builds are non-redistributable. `doctor` displays the license the selected
executable reports. See
[FFmpeg's license information](https://ffmpeg.org/legal.html).

## Detail Files

Open only what you need, with `muse.read`.

- [README.detail-overview.md](README.detail-overview.md) — header, demos, review page, ecosystem table, why, paper, full quick start, platform delivery, 10 design principles. Open for the full introduction.
- [README.detail-tools.md](README.detail-tools.md) — the full table of all 41 tools (analysis, editing, audio, picture, delivery, orchestration) and the audio-as-input rules. Open to check exactly what a tool does.
- [README.detail-agents.md](README.detail-agents.md) — SPEC, contract fields, MCP config and schema sizes, `doctor` capability/font/GPU/CVE/usage detail. Open when integrating an agent or MCP client.
- [README.detail-gotchas.md](README.detail-gotchas.md) — VFR, keyframes, HDR, caption wrapping and sizing, beats, filler, emoji, script fonts, diagnostics, and the rest of the gotchas in full. Open when an edit misbehaves.
- [README.detail-faq.md](README.detail-faq.md) — raw ffmpeg, why 41 tools, what `verified` covers, vertical crops, Vietnamese captions, karaoke engines, HDR → SDR, Remotion, dry runs and plans, burned-in text, no tracking, GPU. Open for the exact limits.
- [README.detail-compat-testing.md](README.detail-compat-testing.md) — FFmpeg version compatibility and parser history, real-footage corpus and benchmark numbers, the caption-delivery test, the one-hour recording measurements, and planning a long edit. Open for the evidence behind a number.
- [README.detail-install.md](README.detail-install.md) — every install route, macOS `ffmpeg-full`, updating, troubleshooting, requirements, stability and breaking changes, development and releasing, full docs list. Open to install, fix, pin or release.
