# ffmpeg-skill contract detail: capabilities and doctor

Detail for `docs/contract.md`; part of the same contract.

## Capabilities

`doctor --json` reports `fonts.scripts.vi` separately for Vietnamese. Its
`available`/ `missing`/ `unknown` status reflects a fontconfig Vietnamese
coverage match or a known Windows font. Caption font selection uses that lookup
for Latin cues marked `--lang vi` or containing common Vietnamese diacritics.
For an explicit family, the coverage diagnostic uses the selected regular or
bold face when it can be identified, including its index in a font collection.
If the selected face cannot be checked, the result records `font_coverage_unverified`.

Names: `ffmpeg`, `ffprobe`, `encoder:<name>`, `decoder:<name>`, `filter:<name>`, `bsf:<name>`,
`external:whisper`, `external:parakeet`. `capabilities.required` is the union of every tool's required list;
`optional` the union of the conditional ones. With detection (the default)
`available`, `missing` and `missing_optional` are added from `doctor`, which reads
`ffmpeg -encoders / -decoders / -filters / -bsfs` and looks for a local whisper or Parakeet. Pass `--static`
to omit detection. Nothing from the environment other than those lists, the
ffmpeg/ffprobe/python versions and the paths of the ffmpeg/ffprobe binaries the tools run
(`ffmpeg_path`, `ffprobe_path`; a font file's path under `fonts` is the other one) is printed; no
environment variables (`doctor`'s `hw.default_on` is a boolean derived from `FFMPEG_SKILL_HW`,
never its value). The two binary paths can sit under a home directory, so read a pasted `doctor`
before posting it.

`filter:delogo` is optional on `redact` (`--mode delogo`). The filter fills a fixed
rectangle from a 1 px ring of the surrounding picture. It is a border blend,
not inpainting, and its pixel formats are 8-bit YUV, so an HDR or 10-bit
source is refused (`color.py --to-sdr` first). `filter:boxblur` stays required
on `redact`, because `--mode blur` is the default.

`external:whisper` is **optional** for two tools since 1.17: `caption.py`
(`--transcribe`) and `silence.py` (`--transcribe` with `--filler`, or since 3.6 with a sentence flag). Neither requires
it — both take a transcript the caller already has (`--srt`/`--words`), and
both refuse with the same install lines when asked to make one with no
engine present. Whisper is never a dependency of this skill.
`external:parakeet` is the same kind of optional capability for the same two flags:
parakeet-mlx, or parakeet-cli with a `.gguf` model it can find. Either engine family
satisfies `--transcribe`; `--engine auto` (the default, or `FFMPEG_SKILL_ASR_ENGINE`) runs
Parakeet for English speech and Whisper for every other language. `--model` (both tools) is the
model; without it `FFMPEG_SKILL_ASR_MODEL` is this machine's default, else `base`. An explicit
`--model` goes to whichever engine runs; a Parakeet model in the variable goes to the Parakeet
engines only, and the Whisper engines keep `base`. `doctor` reports neither variable (it prints no
environment values); the result's `transcription.model` names the model that ran. When no `--language` is given
and no detector can name it, a Whisper engine that can run takes it (whisper.cpp is passed
`-l auto`: its own default is English). When no Whisper engine can take it
(none is installed, every one failed, or `--model` names a Parakeet model), an English-only
Parakeet model is not run on speech nobody named (4.0.0): the call is refused before anything is
transcribed or written (`error.reason: english_only`, or `engine_failed` when a Whisper engine ran
and failed; `engines[].detail` names the flag, `--language` or `--filler-lang`). A multilingual
(v3) Parakeet model assumes nothing and runs. Every whisper.cpp
command that writes a transcript is also passed `-mc 0` (no previous-text context, so one
hallucinated line is not repeated to the end of the file); its language detection is not. The result's
`transcription` says which engine, model and routing decision produced the cues (in every
`--mode`, `mux` included).
Every engine transcribes on the machine running the skill, and the audio is never uploaded. The
skill's own code opens no network connection (`execution.network: false`), but an engine may
fetch its model weights on first use: parakeet-mlx downloads its default
`mlx-community/parakeet-tdt-0.6b-v2` from Hugging Face and openai-whisper its model from OpenAI,
each in its own child process. faster-whisper is a Python library the skill runs inside its own
process, so its first-run download from Hugging Face is made by the skill's process;
`HF_HUB_OFFLINE=1` keeps it (and parakeet-mlx) on the cached copy after that. parakeet.cpp and
whisper.cpp read a model file the user downloaded. `execution.model_downloads` says the same in the
contract, engine by engine, so a caller that sandboxes the network can tell before a first
`--transcribe` that faster-whisper's fetch comes from the skill's own process.

`doctor` has three states per capability. `available` and `missing` come from a listing
that was read; `unknown` means the listing that would prove the capability could not be
read (`ffmpeg -filters` in a layout the parser does not recognise, or ffmpeg exiting
non-zero), and it is never folded into `missing`, so an installed filter is not reported
absent, nor into `available`, so a failed detection is not a pass. `detection` gives the
status (`parsed`, `unparsed`, `failed`, `missing`), row count and detail of each listing;
`errors` lists the unreadable ones. `filter:drawtext` is also rendered once, with the
`fontfile=` the tools pass by default: a crash there makes it `missing`; a crash only on a
bare fontconfig lookup leaves it `available` and adds a `notes` entry (`--font-file`, not a
bare `--font <family>`, on that machine). The filter parser recognises the FFmpeg 6/7 layout
(three flag characters, `..C acompressor A->A`) and the FFmpeg 8 layout (two, `T.
acompressor A->A`) by the io-spec token, so the flag width does not matter; fixtures for
both live in `tests/fixtures/`.

`ffmpeg-skill doctor` exits 0 when every required capability is available, 1 when one is
missing or the Python/FFmpeg is below the floor (`unsupported`, 3.0.0), 2 when none of those
holds but a required capability is unknown. `ok` is true only for 0. The
keys of 0.9.0 (`available`, `missing`, `missing_optional`, `ok`) are unchanged.

`doctor`'s `unsupported` (3.0.0) lists one line per requirements floor this machine is below: a
Python older than 3.10, or an `ffmpeg` whose version reads as older than 6.1 (a git/vendor version
that is not a release number is never listed). The lines are also printed to stderr, and a
non-empty list makes `ok` false and the exit code non-zero; `[]` on a supported machine.

One capability can be neither: `encoder:libx264` (`encoder:libx265`) absent from the build while
`h264_videotoolbox` (`hevc_videotoolbox`) is in it, on a machine that can run VideoToolbox (the
check `--hw` uses: macOS on Apple Silicon). The tools encode with VideoToolbox there without
`--hw`, so the capability is left out of `available`, `missing` and `missing_optional` -- it is not
in the build, and it blocks nothing -- and is named in the additive `covered_by`:
`{"encoder:libx264": "encoder:h264_videotoolbox"}` (`{}` for every other build, which reports what
it always did). `ok` and the per-tool `usable` follow what will run, a tool that needs the covered
capability lists it in its own `covered_by`, and `notes` says its output is not CRF-equivalent.
The contract's `capabilities.required`/`optional` lists still name `encoder:libx264`: they say what
the tool needs from a build, not which encoder satisfies it on a given machine.

`doctor`'s `tools` field folds that same per-capability `state` into a per-tool answer:
`{"<tool>": {"usable": "yes"|"no"|"unknown", "missing": [...], "fix": "...", "unknown": [...], "covered_by": {...}}}`.
`missing`/`unknown` list only that tool's own required capabilities that are in that state
(`missing` is absent when there is none, same for `unknown`); `fix` is a one-line, plain-language
remedy for each missing capability, joined with "; " when there is more than one. Since 3.0.0 a
Python or FFmpeg below the floor makes every tool `usable: "no"`, with doctor's `unsupported`
lines repeated under the tool's `unsupported` and the upgrade in `fix`. This exists so
a caller does not have to cross-reference `available`/`missing` against each tool's own required
capabilities by hand to answer "can I run `caption.py` on this machine right now" -- `doctor`
passing overall does not mean every tool is usable (a plain Homebrew `ffmpeg` on macOS is `ok`
for tools that don't need `subtitles`/`drawtext`/`zscale`, but `caption.usable` is `"no"`).

`doctor`'s `ffmpeg_path`, `ffmpeg_source`, `ffprobe_path` and `ffprobe_source` name the binary the
tools actually run (`null` when none is on PATH). `*_source` is `"path"` (what PATH resolves) or
`"homebrew-ffmpeg-full"`: on macOS, when the binary PATH resolves is Homebrew's lean `ffmpeg` /
`ffmpeg@N` formula (its real path is under `<prefix>/Cellar/ffmpeg…`) and the same prefix has the
keg-only `opt/ffmpeg-full/bin/<name>`, the tools run that one (#317), because `brew install
ffmpeg-full` does not put it on PATH and the lean build has no drawtext/subtitles/zscale. Nothing
else is substituted. `ffmpeg` and `ffprobe` (version strings) keep their meaning; the four keys are
additive.

`doctor` reports the selected FFmpeg executable's build license under `ffmpeg_license` in JSON
and in the human-readable report. It reads the executable's `-L` notice locally with a 10-second
timeout. The field is an SPDX identifier for a recognized GPL or LGPL notice, `"nonfree"` for
FFmpeg's nonfree build notice, or `null` when the binary or its notice could not be read or
recognized. The result is informational and leaves capability decisions and the exit code unchanged.

`doctor`'s `ffmpeg_tested` field (#556) says whether the FFmpeg the tools run is one the test suite covers:
`{tested: "6.x-9.x", build: release|git|unknown, covered, why?}`. When it is not (another major, a git
or vendor build, an unreadable version), doctor prints a warning line and every tool adds one
`ffmpeg_version_untested` warning to its result; nothing is refused and the run goes on as before.

`doctor`'s `ffmpeg_security` field compares the `ffmpeg` and `ffprobe` versions with a small table of
high-severity FFmpeg CVEs and the first upstream release on each branch that carries the fix. The table is
hand-maintained in `scripts/_contract.py` (`FFMPEG_ADVISORIES`), copied from
<https://ffmpeg.org/security.html> and last checked on 2026-10-22; the document repeats both as `source`
and `checked`. Nothing is fetched: the check is offline, like the rest of the skill. On that date it holds one row:

| CVE | What | CVSS | First fixed upstream |
|---|---|---|---|
| CVE-2026-8461 ("PixelSmash") | MagicYUV decoder heap out-of-bounds write | 8.8 | 8.0.3 (8.0 branch), 8.1.2 (8.1), 9.0 (9.0); no 7.1.x, 7.0.x or 6.1.x release is listed with the fix |

AISLE's CVE-2026-64830..64835 were not on security.html on that date, so they have no row yet.

`{"source": "https://ffmpeg.org/security.html", "checked": "2026-10-22", "ffmpeg": {"version": "...", "status":
"older_than_fix"|"not_older"|"unknown", "advisories": [{"cve", "name", "component", "kind", "cvss",
"first_fix", "fix_on_branch", "branch"}]}, "ffprobe": {...}, "warnings": ["..."]}`. The leading upstream
number is read from the version (`8.0.1-3ubuntu2` is 8.0.1). A version on a branch the table lists is
compared with that branch's fixing release; a version on an older branch, which has no fixing release, with
the oldest release that has it (`fix_on_branch: false`). A version with no release number (a git snapshot,
`N-12345-g…`), or no binary, is `unknown` and never warned about. Each distinct version that is older gets one
line in `warnings`, also printed to stderr (in plain and `--json` mode). The line says the build is older than
the upstream fix and that a distribution package may have backported it without changing the version; it does
not say the build is vulnerable, and it names an update command (apt for an Ubuntu/Debian version, else by
platform). Like `gpu_encoders` and `fonts`, it never affects `ok`, any tool's `usable` or the exit code.

`doctor`'s `gpu_encoders` field reports GPU-backed encoders (`nvenc`, `videotoolbox`, `qsv`,
`vaapi`, `amf`) present in this ffmpeg *build*, read from `-encoders` alone — `{"status":
"parsed"|"unparsed"|"failed"|"missing", "present": [...]}`. It proves the build shipped the
capability, not that the GPU/driver on this machine will accept a job (that needs a real
encode, which this introspection never runs). No tool declares or requires a GPU encoder, so
`gpu_encoders` never affects `ok` or any tool's `usable` (`covered_by`, above, is the one place a
VideoToolbox encoder counts, and only for a libx264/libx265 the build lacks). `--hw` (and
`FFMPEG_SKILL_HW=1`, which `export.py`'s delivery presets ignore) puts h264/hevc/prores encodes on
VideoToolbox on Apple Silicon only, and off macOS SDR h264/hevc encodes on NVENC where the build lists it, never by default (a build without libx264/libx265 excepted). A job VideoToolbox or NVENC refuses (the encoder could
not open, or its compression session failed) is re-encoded on the CPU and said so in the result's
`hw.fallback`/`hw.notes`; any other failure is not retried. When `FFMPEG_SKILL_HW=1` rather than `--hw` chose the GPU and the GPU ran,
`hw.notes` also says so, with the file-size cost and `--no-hw` as the remedy for a final
deliverable. `doctor`'s `hw` field is `{platform_ok, default_on}` (`platform_ok` off macOS: the build lists
`h264_nvenc` or `hevc_nvenc`, which does not prove the driver takes a job) — normalised
booleans, never the environment value.

`doctor`'s `fonts` field reports whether the default drawtext font (`caption.py`'s
`--animate`/`--karaoke`, `graphics.py`'s templates — `BRAND_DEFAULTS["font"]`, `"DejaVu Sans"`)
is actually installed — `{"default_font": "...", "status": "available"|"missing"|"unknown",
"detail": "..."}`. drawtext's `font=` is a fontconfig name lookup, and fontconfig silently
substitutes the closest match for *any* name, known or not — a missing font never fails the
encode, so drawtext's own exit code cannot detect it. `fc-match` is queried instead: `available`
when it resolves the name to itself, `missing` when it substitutes a different family, `unknown`
when `fc-match` itself is not on PATH or fails. Like `gpu_encoders`, this is purely informational
and never affects `ok` or any tool's `usable` — a substituted font is not a broken tool, just a
typeface the caller didn't ask for.

Since 1.12 the same field also carries `scripts`: one entry per writing system the tools detect,
`{"ja": {"status": "available"|"missing"|"unknown", "file": "/path/to/font.ttc"|null}, "zh": ...,
"ko": ..., "ar": ..., "he": ..., "hi": ..., "bn": ..., "ta": ..., "th": ..., "lo": ..., "ru": ...,
"el": ...}` (`bn`, `ta` and `lo` were added in 1.15). It answers "which
languages can this machine actually render", which no filter or encoder capability asks:
`available` means `fc-list :lang=<code>` (Linux/macOS) or a known system font file (Windows) covers
the script, `missing` means fontconfig knows none, `unknown` means there is no working fontconfig to
ask (no `fc-list` on PATH, or it failed). `caption.py`, `graphics.py` and `overlay.py --text` resolve
a font by script automatically and fail with `kind: input` rather than render boxes **only for
`missing`**: `unknown` is not `missing` here any more than anywhere else in this document — the job
runs with the font as given and a `font_coverage_unverified` warning says the coverage could not be verified. So a
`missing` script here is a job that will not run until a font is installed — but, like the default
font, it never affects `ok` or any tool's
`usable` (the tool works, this machine just has no glyphs for that language). The plain-text
`doctor` summarises the whole map on one `fonts:` line, which also carries the default font's
`detail` in brackets when its status is not `available` and that detail is short enough to keep the
line to one screen width; a longer explanation, and the per-script files, are `--json` only.
`--lang`/`--language` (caption, graphics) is the hint that says whether Han-only text is Chinese,
Japanese or Korean.

Since 1.15 `fonts` also carries `emoji`: `{"mode": "color"|"png"|"mono"|"none", "color_font": "Noto
Color Emoji"|null, "color_font_file": "..."|null, "libass_color": true|false|null, "libass_glyph": true|false|null, "assets":
"/path"|null, "detail": "...", "fix": "..."}`. `libass_color` comes from a **render probe** — one
64x64 frame with an emoji cue through `subtitles=`, chroma-tested — because an installed colour
emoji family proves nothing: Noto Color Emoji installs cleanly on builds whose libass still draws a
monochrome outline. `null` means the probe was not run: `contract --json --static` (and every other
static/JSON-only path) skips it, exactly as it skips the rest of the environment detection. `mode`
is `color` when the probe says colour, else `png` when an emoji assets directory resolves, else
`mono` when some installed face has a glyph, else `none`. Since 3.1.2 `libass_glyph` asks a second
question when there is no colour: does libass draw an emoji glyph at all, or only what it draws for
U+10FFFD, a code point no font has (the empty `.notdef` box Apple Color Emoji gives libass on macOS)?
`false` makes `mode` `none` (`png` when an emoji assets directory resolves: the PNG route draws
them). `caption.py --emoji mono` (which never uses assets) then refuses (`kind: input`) rather than
burn empty boxes; `--emoji auto` leaves the emoji out of the drawn text, as with no emoji face at all,
and says so (warning `emoji_not_drawn`). A `--fonts-dir` is searched by the probe too. Informational like the rest of `fonts`:
it never moves `ok` or any tool's `usable`.

`caption.py`, `graphics.py` and `overlay.py` gained `--emoji auto|color|png|mono|none`,
`--emoji-assets DIR`, `--emoji-scale FLOAT` and `--emoji-max N` in 1.15 (`overlay.py` never read the last
three: deprecated in 4.20.2 and removed in 4.22.3, #749); `graphics.py` also gained
`--text-render auto|ass|drawtext` and `--write-ass PATH`. New success keys: `emoji`
(`{"mode", "count", "clusters", "assets", "missing", "overlays"}`) on `caption.py` and
`graphics.py`, and `text_renderer` (`"ass"`|`"drawtext"`), `script` and `ass` (the generated file,
when one was written) on `graphics.py`. `--json-brief` carries `emoji.mode` and `emoji.count` only.
All additive: `contract_version` stayed 1.0 (it became 2.0 in 3.0.0).
