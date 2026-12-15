# FAQ — detail

Detail for [README.md](README.md). Open this only when you need the exact specification, numbers or procedure in this range; the short version is in README.md.

## FAQ

### Can I pass raw ffmpeg arguments, or a filter_complex?

Each operation is a script whose flags are its argparse parser, and that parser is what `contract --json` and the MCP `inputSchema` are built from. CI fails the build when those drift from the scripts. A caller-supplied filter graph, `-vf` string, or other ffmpeg option is not an argument any script accepts. `doctor` reads `ffmpeg -filters` (and `-encoders`, `-bsfs`) and reports a filter a tool needs before a job runs into it. MCP does accept an `argv` array, and that array is the named script's own CLI flags, still bound to that script: the script's flags, never an ffmpeg command line and never a shell.

### What if I need an option no tool exposes?

For immediate use, run FFmpeg directly outside the skill. To request support in
the skill, open an issue with the FFmpeg option, the kind of footage it applies
to, and the result you need. New options are added as typed flags with tests
and appear in the CLI and MCP schemas through the same contract.

### Why 41 tools? Isn't that overkill?

One tool per job, because each job promises something different, and the tool measures that promise after the run. `loudness.py` re-measures integrated loudness and true peak. `cut.py` reports how far a cut snapped to a keyframe. `silence.py` returns the ranges it kept. `export.py` checks the preset's maximum length. A value a tool cannot read fails that step as `not_measured`; it does not pass. One tool with a mode flag would need as large a schema, and its checks would be vaguer.

An agent does not read 41 schemas. Over MCP, `tools/list` advertises the core 12. The other 29 are called by name through `tools/call` when a job needs one, and `FFMPEG_SKILL_MCP_FULL=1` lists all 41. The groups are the ones in [Tools](README.detail-tools.md#tools).

The group-by-group table of the core 12 against all 41 is in [README.md](README.md#tools).

Without the other 29, an agent writes raw ffmpeg for those jobs, and a mistake there often still exits 0:

- `stabilize.py` runs vidstab in two passes, and the second pass needs the first pass's transforms file.
- `color.py` builds the HDR-to-SDR chain. With a wrong colour tag the run still finishes, and the picture comes out washed out.
- `join.py` puts transitions between clips that differ in size, frame rate or audio layout. Done by hand, those clips have to be normalised first or xfade fails.
- `sync.py` and `multicam.py` find the offset between two recordings by audio cross-correlation. No ffmpeg filter measures it.

Every command a tool records as run is in its `--json` `commands` (`batch.py` lists none of its steps' commands, and a measurement pass is listed only where the tool records it), shell-quoted so it can be pasted and run again, except a line that names a file the tool wrote for the run and removed when it exited (such as a concat list, an ffmetadata file, a drawtext text file, a two-pass log or a stage's intermediate), and `--dry-run` on a writing tool prints the commands without writing the output (some dry runs still run a measurement, and `verify.py` ignores `--dry-run`: see below). In the 100-prompt agent eval (1.17.0, [Tested on real footage](README.detail-compat-testing.md#tested-on-real-footage)) the agent made no raw ffmpeg calls and reported no false successes.

### What does `verified` check, and what can it not tell me?

`verified` covers what can be measured from the file. Each tool measures its output again: the probe (the file opens, its duration, codecs, size and frame rate) and the tool's own promise. For example, loudness and true peak after `loudness.py` or `export.py`, the length against the asked one, and for `cut.py`, `join.py` and `export.py` the stream count, where picture and sound end, and whether both ends of every stream decode. `check.py` grades a file against a platform's limits. A value that cannot be read fails its step as `not_measured`; it does not pass.

It cannot tell you whether the result looks or sounds right, and the result says so: every writing tool lists the properties it did not measure in `unverified`. Examples are `picture_content` (what is in the frame), `subject_framing` after a reframe, `legibility` of captions and titles, and `rendered_placement` where it was not measured (a burned caption, an overlay and a graphics template report the `placement` box they drew; `render.py` does not), `grade_look` after a colour conversion, `removed_span_content` after a silence cut (whether a removed span held speech), `mix_balance` and `lip_sync`. For those, look at frames with `look.py` (a contact sheet, or `--safe` for a platform's UI zones) and listen where the result points you. `silence.py` lists the level at every cut, and `cut_warnings` names the cuts that may have landed in a breath or a word's tail.

For a single-file video delivery other than GIF, the call fails if an expected picture or audio stream is missing, the
video codec (for an editing master also its profile and pixel format), dimensions or fixed frame rate differ from the preset, or the output exceeds a duration or file size limit.
The written file stays available for diagnosis. When a platform preset specifies loudness, a failed loudness check
marks the export unverified so the caller can decide whether to normalize or retry.

`check.py --content` looks for black frames, freezes, flashes, dropped or repeated frames, silence and audio dropouts where
the relevant stream exists. Review WARN rows for checks that could not measure a property.
Delivery templates run these checks on the written file by default. A single-template render
includes the rows in `check.checks` when it reaches the check stage. A dry run
records `check_dry_run` and leaves `check` null. A real check adds decode time. For an intentional exception,
fill the template with `--write-project` and set `"check": {"platform": "...", "content": false}`
in the project before rendering. After a failed check, choose a new output or pass
`--overwrite` to intentionally replace the retained file. JSON `commands` records
the render's FFmpeg command lines. A single-template render lists content-check commands in
`check.commands`. A social pack reports a verdict per output. Run `check.py FILE --platform NAME --content`
on an individual file for its full rows and commands.
For separate recordings, `sync.py` measures audio offset. Use `--fix-drift` to also
request a drift measurement, which may be unavailable for short or low-confidence recordings.
Review lip sync by watching and listening to the delivered file.

When a real export fits video into a preset frame, `picture` gives the rectangle for pad, blur fill or crop if the measurement succeeds. If it fails, the report carries `measured: false` and a reason. A project render carries its fit and export reports in `stage_pictures` and the final framing report in `picture` when available. Dry runs omit both fields.

A contact sheet surveys one file. To inspect a cut's first frame, put the requested source
position beside the output start with
`python3 scripts/look.py source.mp4 --at 12.5 --compare cut.mp4 --compare-at 0 -o start.png`.
Open the PNG to check the two frames. For several cuts, pair the source in-points with their
positions in the output by repeating both time flags.

### How do I finish a vertical crop for Reels?

On a 1920×1080 source, the first command below centre-crops to **608×1080**.
The Reels preset scales it to the **1080×1920** delivery frame and applies audio
correction if required. To do the whole delivery in one project, use `render.py --template reels`.

```bash
python3 scripts/fit.py source.mp4 --aspect 9:16 --fit crop -o vertical.mp4
python3 scripts/export.py vertical.mp4 --preset reels -o reels.mp4
python3 scripts/check.py reels.mp4 --platform reels
```

When an export returns a `loudness` block, `lufs` is the written file's reading,
or `null` if unavailable. `loudness.normalized` records whether export applied
correction. `loudness.ok` is true or false when the target can be evaluated, and
`null` when it cannot. Since 4.0.0 a platform preset corrects a miss by default
(`--no-normalize` measures and reports only, as 3.x did); with `--no-normalize`, use the
`loudness.py` command in the warning.
A silent track needs usable source audio before its level can be corrected.

### Are silence removal and captions stable?

They are the most used tools here, and they are tested on every pull request and every push to `main` on Linux, macOS and Windows, with FFmpeg 6.1 to 9. On 20 test files with known gaps, `silence.py` missed none and left at most 1 ms of silence (see [Tested on real footage](README.detail-compat-testing.md#tested-on-real-footage)). A cut keeps `--margin` seconds of air on each side, 0.2 s by default; raise it to 0.3 s for a speaker who trails off. `--speech-aware` keeps the short breaths inside a sentence. Filler words are removed only from measured word timings (`--words` or a local `--transcribe`), never guessed. `--timemap` writes where each kept and removed range sits in the source and the output, for re-timing subtitles. If `--threshold` is set high enough to cut into a breath or a weak word ending, the result warns at that cut.

`caption.py` burns SRT/ASS or muxes them as soft tracks, fits the size to the platform's safe area, and picks a font that covers the script (Japanese, Chinese, Korean, Arabic, Thai, Hindi and others). It needs FFmpeg's `subtitles` filter (libass); `doctor` reports whether this build has it. Placement and legibility are listed as `unverified`, so look at a contact sheet before delivering. Speech-to-text runs on a local engine you install; its first run may download a model.

#### Vietnamese captions

Check `doctor --json` → `fonts.scripts.vi` for Vietnamese font coverage.
Use `caption.py input.mp4 --srt vi.srt --lang vi` to burn reviewed UTF-8 captions.
The font lookup also recognizes common Vietnamese accents in unlabelled cues.
For local speech recognition, use
`caption.py input.mp4 --transcribe --lang vi --engine faster-whisper --model base`.
Use a multilingual Whisper model and review its transcript before delivery.
The Vietnamese regression tests cover font selection and burn-in from SRT.

### Which engine provides word timestamps for karaoke?

With `caption.py --transcribe --karaoke`, the speech engine supplies word timestamps for the highlights. In `--engine auto`, eligible English speech can use Parakeet first. Auto prefers Whisper engines in this order: whisper.cpp, faster-whisper, OpenAI Whisper. An engine's failure can stop automatic selection, for example when the language is known and whisper.cpp fails to produce word timings. Use `--engine` to select an engine explicitly and `--model` to choose a model. Some engines download the selected model on first use. Whisper.cpp needs a local model file.

Run `doctor --json` and inspect `speech_engines` for Whisper startup checks and errors. The faster-whisper entry includes the installed PyAV version when readable. Startup checks run without loading a model. Model availability and word timestamps are checked when you transcribe.

### How well does HDR to SDR work, and what should I watch for?

`color.py --to-sdr` converts PQ (HDR10), HLG and iPhone Dolby Vision 8.4 to SDR BT.709 with real tone mapping (`zscale` and `tonemap`, `hable` by default; `mobius`, `reinhard`, `clip`, `linear` and `gamma` with `--tonemap`). BT.2020 footage on an SDR transfer gets a gamut conversion only. Watch for four things:

- It needs `zscale` (libzimg). The plain Homebrew `ffmpeg` lacks it, so use `ffmpeg-full` (keg-only: see [Install](README.detail-install.md#install) for putting it on `PATH`); `doctor` reports whether it is there.
- `--peak` (default 1000 nits) is the PQ source's brightest level, the one that becomes SDR white: set it to how bright the source was mastered (its MaxCLL or mastering peak). Too high dims the picture; too low clips the highlights. HLG always peaks at 1000 nits, so `--peak` does not apply to it.
- Tone mapping is a judgement, and the result says so (`grade_look` in `unverified`). Compare frames with `look.py`, and try another `--tonemap` if skin or skies look off.
- An HDR source that only needs to play everywhere may not need converting at all. `--strip-dovi` removes the Dolby Vision layer from an iPhone clip, keeping its HLG picture, with a stream copy.

### How does ffmpeg-skill compare with Remotion?

ffmpeg-skill edits footage you already have, on this machine, with FFmpeg tools whose flags are a machine-readable contract (`contract --json`). Remotion renders a video from React components. They complement each other: this repository does not call Remotion, and a file Remotion writes is an ordinary input (`probe.py`, `cut.py`, `fit.py`, `export.py`, `check.py`). [`remotion-ffmpeg-skill`](https://github.com/kajisho5/remotion-ffmpeg-skill) joins the two. It measures the footage with this repo, draws the graphics in Remotion from those measurements, and checks and delivers the result with this repo again. Install both (`npx ffmpeg-skill`, then `npx remotion-ffmpeg-skill`). As with the other skills, the dependency runs one way: it calls these tools, and nothing here calls it. HyperFrames renders a video from HTML and is the same kind of neighbour: a file it writes is an ordinary input too.

### Does it validate the filter graph before running?

No. `--dry-run` prints the ffmpeg command a writing tool would run and does not start ffmpeg, so ffmpeg never parses that filter graph. ffprobe still runs when the tool probes an input that exists. Unless `--overwrite` is passed, an existing output is refused (`kind: input`) before ffmpeg. An output that is the same file as an input is refused either way. No media file is written, and `verified` is false; `--plan FILE` does write the plan JSON. A path that is not on disk yet is not measured: the probe is a stub (0×0, duration 0), so a number taken from it is not a measurement. A plan is not a promise of the outcome: `cut.py`'s plan of a stream copy names in `possible_reencode_reason` what a real run may still re-encode it for (`tolerance`: where the copy lands is measured from the written file). A real `render.py` run starts with its own dry run, so when that dry run is refused because a stage needs a filter or an encoder the build lacks, the real run is refused the same way before the first stage encodes. The measuring tools (`probe`, `check`, `sync`, `multicam`, `scenes`, `cropdetect`, `report`, `silence`, `loudness`, `stabilize`) still run their measurements; only the artifact is skipped, and `silence` with `--transcribe` (with `--filler` or a sentence flag) also runs the speech engine, which may download a model. `overlay` measures the lines of a multi-line `--text` with one drawtext on a generated frame on FFmpeg 8.0, 8.0.1 and 8.1.0, where it draws them one by one. `metadata` with `--auto-chapters` and `cut` with `--snap beats` decode the input for their measurement, and `render` and `batch` run each stage or step as its own dry run, so a measuring stage measures an input that exists; a stage or an item a real run would serve from its cache is not run, as the real run does not run it (`render`'s `cache.would_hit`; `batch`'s row `cached: true`, with what the run that stored it measured and verified). `verify` accepts `--dry-run` and ignores it: its steps run, and its document says `dry_run: false`. `--plan FILE` is that dry run written down — the planned argv, the command lines, and a fingerprint of each existing input (size, plus a sha256 of the first and last 8 MiB). `render.py` and `verify.py` refuse `--plan`. `render.py FILE` runs a plan only when those fingerprints still match (a mismatch is refused with each input's expected and actual fingerprint in `error.details`, and logged to `<plan>.audit.jsonl`), by running the tool again with the planned argv, not by executing the recorded ffmpeg lines; `--dry-run` on that run only prints them. `doctor` reports whether the filters, encoders and bitstream filters the contract names are in this build (`ffmpeg -filters`, `-encoders`, `-bsfs`) and which fonts are installed. A name in that listing is not a check of the graph this command would build, and a listed GPU encoder is not a successful encode.

### Can it remove burned-in subtitles or logos?

A rectangle you already know, sitting still for the whole clip, can be filled from the picture around it with `redact.py --mode delogo` (ffmpeg's `delogo` filter). That is a 1 px border blend. It is not inpainting: a logo that moves, or burned-in subtitles whose position changes, is out of scope. The same known box can be obscured instead, with `--mode blur` or `--mode pixelate`. None of the three finds the box. `delogo` also needs the box at least 1 px inside the frame, and it only interpolates 8-bit YUV, so an HDR or 10-bit source is refused until `color.py --to-sdr`.

### Does it auto-track faces or subjects for reframing?

No. `fit.py --fit crop` keeps one fixed window, centred unless you pass `--crop-x` and
`--crop-y`, and nothing finds a face or a subject. To follow one that moves, give it a path:
`--crop-path FILE` takes timed window positions (a detection-skill `reframe@1` document, or
`{"width", "height", "points": [{"t", "x", "y"}]}`) from whatever measured them and moves the window
along them, cutting at a shot boundary. Or split the clip where it moves (`cut.py`) and give each
segment its own `--crop-x`, then `join.py` them. Check
`crop_check.review_points` for sampled moments when luma motion or edge detail falls
outside the kept window. Use `look.py OUTPUT --at TIME` with an indicated
`output_time_estimate` to inspect one. `fit.py --rect` cuts the rectangle you pass.
`cropdetect.py --motion-centre` reports where motion sat each second. `sphere.py`
points a 360 view where you aim it. Subject framing still needs visual review.

### Does it encode on the GPU?

The GPU encode path a tool will actually take is Apple VideoToolbox on Apple Silicon (h264, hevc and prores) and NVIDIA NVENC off macOS (`h264_nvenc`/`hevc_nvenc`, SDR only; an HDR source stays on the CPU). `--hw` asks for it on that call. `FFMPEG_SKILL_HW=1` makes it the default for every re-encoding tool except `export.py`'s delivery presets, which take `--hw` on their own (or `render.py --hw` for a whole project). AV1 stays on SVT-AV1. QSV, VAAPI and AMF are reported by `doctor --json`'s `gpu_encoders` when the ffmpeg build was compiled with them, and no tool encodes with them. One build is the exception to opt-in: with no `libx264` and no `libx265`, and with `h264_videotoolbox` or `hevc_videotoolbox`, those encodes use VideoToolbox without `--hw` and the result says `hw.source` is `"auto"`. `--no-hw` still asks for the CPU encoder. A GPU job the hardware or driver refuses is re-encoded on the CPU and the result says so (`hw.fallback`), and a GPU encode adds a `notes` line that it is not the CPU encode.
