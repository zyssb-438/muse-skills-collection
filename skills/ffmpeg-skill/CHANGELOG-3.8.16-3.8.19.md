# Changelog detail — 3.8.19 down to 3.8.16

Verbatim release notes, as originally published, for 3.8.19 down to 3.8.16: side-input output guards, blurred-pad and sequence-frame checks, broll/grid stills, brand-key refusal, audit #465 shared-code and MCP items, VFR fps-filter conform, odd-pixel overlay/crop, one-clip timeline sizing. The curated index is `CHANGELOG-3.x.md`; the current state is `CHANGELOG.md`. Open this file for a specific change's exact wording, PR number, measurement, or rationale in this range. Defaults stated here may have been superseded later — the index lists the ones that were.

## 3.8.19

_Automated release: version and notes generated from pull requests merged since 3.8.18._

### Fixed

- **An output named like a file the run reads but does not hand to ffmpeg as `-i` is refused
  (#522).** `sync.py REF SECOND --trim-second --overwrite` replaced REF when REF was named
  `SECOND_synced.mp4` (the default output name) or given as `-o`: the command reads SECOND alone,
  so the output-is-input guard never saw REF. The same held for `cut.py --snap-source`,
  `metadata.py --chapters`, `graphics.py` and `overlay.py --brand`/`--font-file`, `silence.py
  --words`/`--filler-words` and `join.py --list`. Each is now refused, `kind: input`,
  `reason: output_is_input`, before anything is written and in a dry run.
- **`verify.py` no longer replaces an existing `<stem>_cues.txt` in `--out` without
  `--overwrite` (#522).** The caption step fails on it (`reason: output_exists`) and the file is
  left as it was; a link or a folder at that name is never written through. A `--report` that
  names a file the steps write is refused before any step runs (`reason: output_path_taken`); it
  replaced that file with the Markdown.
- **A blurred pad on a small frame no longer fails inside ffmpeg (#527).** `fit.py --fit blur`,
  `--pad-fill blur` and `waveform.py --image-fit blur` gave the chroma planes the luma's blur
  radius, which a 4:2:0 frame's half-size planes cannot hold (a 160x120 source to 9:16: "radius 20
  ... must be <= 17"). `redact.py`'s blur assumed 4:2:0 and failed on a 4:1:1 or 4:1:0 source.
  The chroma radius is now measured on the planes' own size; on a frame large enough the output
  is unchanged.
- **`fit.py --smooth interpolate --fps N` makes its in-between frames at N (#527).** They were
  made at the source's rate and then repeated to reach N: a 2x slow motion to 60 fps from 30 had
  every other frame a copy. A VFR source whose speed change conforms the picture now says so on
  stderr, as one conformed by the fps filter does.
- **`sequence.py` refuses a frame that does not decode (#529).** Only the first frame was probed;
  a later file named as an image that is not one (a text file called `.png`, a truncated PNG) was
  left out while the frame before it was shown in its place, and the run reported success. Every
  frame is decoded once before the encode (ffprobe, so a dry run checks too) and the run is
  refused, `kind: input`, `reason: still_unreadable`, naming the frames. When ffprobe cannot read
  the frame list back, a note says the frames were not checked and the encode runs.
- **A side file named like a brand file's font or logo is refused (review of #534).**
  `graphics.py --write-ass`, `caption.py --write-srt`/`--write-ass` (and its `--plan`), and
  `render.py --template --write-project` with `--overwrite` replaced the brand's `font_file` or
  `logo` with the text they write; only the brand file itself was guarded.
- fix: sync --trim-second and other side inputs as outputs, the blurred pad on a small frame and sequence's bad frames (#534)

## 3.8.18

_Automated release: version and notes generated from pull requests merged since 3.8.17._

### Fixed

- **What was left of the old grouped issues #402, #403, #404 and #429 (#510).**
  - `broll.py --insert` with a still picture and a `--from` past 0 shows it for the whole
    cutaway; A showed instead, since the still is one frame at 0 and the trim kept nothing (with
    `--from 0` it was one frame through 3.8.11; 3.8.12 holds B's last frame), however short the
    window, and a still that image2 gives a one-frame duration (a TGA) is not refused as too
    short. `grid.py` with a
    still as one cell fills that cell for the grid's length; the still was counted as 0 s, so the
    grid was 0 s long and
    the run ended in a traceback; with a still as the first cell and no `-o`, the grid is named
    `.mp4`. A grid of stills only is refused, naming `insert.py`.
    `overlay.py STILL --image LOGO` (a still as the main picture) writes one picture; it ran until
    its timeout, since `-shortest` never ended the looped layer over a main without a duration.
  - A font file that is not there or is not a font is refused (`kind: input`) by `overlay.py
    --text` and `graphics.py`, from `--font-file` or a brand file's `font_file`, and by
    `caption.py --mode burn` from a brand file's `font_file` (not by `graphics.py --template
    progress`, which draws no text, nor by `caption.py` with no input video, which writes only the
    SRT). On FFmpeg 6.1.1 the text was drawn in a
    fontconfig default face and the result said `font_used.substituted: false`.
  - A brand file key that no tool reads is refused (`kind: input`, with the nearest known key),
    in every block, as render.py refuses an unknown project key. A misspelt key (`"safe_margn"`,
    `"colours"`) was dropped and the default drawn. `loudness`, which no tool reads and the shipped
    example carried until 3.8.8, is not refused: it gets a note. A brand file that relied on an
    ignored key being accepted now fails until the key is removed.
  - `report.py --pack` takes only the table `render.py --template all` writes (its five columns,
    its delimiter row under them, five cells in every later row, the first table in the file);
    any Markdown with a table was rendered as a
    pack and reported `verified: true`.
  - A test now pins that an output with no integrated loudness gets a `loudness` step that is not
    ok and says `not_measured` (the behaviour since 3.6.7).
- fix: leftovers of the audit, the open items of #510 (#532)

## 3.8.17

_Automated release: version and notes generated from pull requests merged since 3.8.16._

### Fixed

- **Shared code and the MCP server: the fourteen open items of audit #465.**
  - A file with an image name that ffmpeg cannot decode as one (a text file named `.png`) is
    refused as `kind: input`, `reason: still_unreadable` (A184) wherever a tool probes it (every
    input but `sequence.py`'s frames after the first). `probe.py` reported
    it as a 0x0 picture and exited 0, `check.py` and `insert.py` died with a traceback and no JSON,
    `overlay.py --image` with one had not finished after 120 s on a 2 s clip, and the other
    tools failed inside ffmpeg or with a misleading refusal.
  - `render.py` runs a plan recorded with `--json-brief` (A181); it crashed on the brief
    document's command count. A new plan no longer records the flag.
  - A sibling script past its outer ceiling (a `render.py` stage, a `batch.py` step, an MCP call)
    is sent SIGTERM and killed only if it has not exited 15 s later (A183). The SIGKILL left its
    partial output under the final name and its output lock behind. `verify.py`'s per-step
    `--timeout` stops a step the same way (found by the sweep: each timed-out step left its partial
    output and lock in `--out`), and so does a SIGTERM or Ctrl-C to `verify.py`, which used to exit
    and leave the step running. On Windows, where no handler runs, the tool and its ffmpeg are
    killed together with `taskkill /T /F`; its lock and partial output stay (the next run takes the
    lock over, and refuses the partial output unless `--overwrite`). Without taskkill only the tool
    is killed.
  - An unknown colour name (`grey`; ffmpeg's is `gray`) is refused before ffmpeg runs, dry runs
    included, for every colour flag `validate_color()` checks (A189); it failed inside ffmpeg as
    kind ffmpeg.
  - Every still with a `%` in its name is read as that one file (A7): the emoji overlay PNGs of
    `caption.py` and `graphics.py`, and the stills `grid.py`, `broll.py` and `join.py` take, went
    to image2 without `-pattern_type none`, which opened `st1.png` for `st%d.png`. `run()` now adds
    it to every such input.
  - A hard link to the input given as the output is refused as `output_is_input` (A5), as is the
    input's name in another case on a case-insensitive volume (not measured here); `--overwrite`
    replaced it. The side-file guards compare files the same way, and `caption.py` refuses such an
    `-o` before it writes its SRT or ASS.
  - Two runs that find the same stale output lock no longer both take it over (A186): the lock is
    judged, removed and replaced inside a section the OS holds (`flock`, `msvcrt.locking`), which
    a paused run keeps and a killed one releases, and a run removes its own lock at its end there
    too. Where the filesystem has no OS file lock, a stale lock is refused with a note to delete it
    by hand. A new lock holds its pid from the moment it exists (it was briefly empty, which reads
    as stale), and on Windows a finished process whose handle is still open no longer counts as a
    live holder.
  - `batch.py` leaves no `out/` or `out/.work` behind when it refuses a run before any item starts
    (`--jobs`, an output collision) or matches no file (A187), and `verify.py` no new `--out` folder
    when its `--report` is refused (found by the sweep).
  - `caption.py` wraps a cue with a very long hyphenated word in time linear in its length (A11);
    a 1 KB word took seconds and 4 KB minutes.
  - `metadata.py --auto-chapters` refuses a `--chapters-out` or `--description-out` at the default
    output name (A6); the chapter text replaced the video it had just written.
  - `render.py` keeps a stage command whose argument holds a line break (a two-line `--title`) as
    one command (A4); it became two records, the second passed on as prose.
  - MCP: a failed call carries its failure document in `content` as well as `structuredContent`
    (A22), which protocol 2024-11-05, the one the server negotiates, does not have. `ping` and the
    other requests are answered while a tool runs, and `notifications/cancelled` stops the call it
    names, with no response sent (A24): on POSIX its tool removes its partial output; on Windows
    its process tree is killed, as on a timeout above. Calls still run one at a time, in order, and
    the next starts only once a cancelled one is stopped. Only a `"jsonrpc": "2.0"` notification
    cancels. The tool specs are built once, before the first call: a `tools/call` and a
    `tools/list` on a fresh server could run a tool's `main()` for real. The `hdr` prompt's
    `strip_dovi: true` gives the `--strip-dovi` recipe (A23); it was taken and changed nothing.
- fix: shared code and the MCP server, the open items of audit #465 (#530)

## 3.8.16

_Automated release: version and notes generated from pull requests merged since 3.8.15._

### Fixed

- **A variable-rate source is conformed by the `fps` filter, and its picture stays with its sound
  (#512).** The re-encoding tools that conform a VFR source through `cfr_args` (`broll`,
  `caption`, `color`, `crop`, `cut`, `deinterlace`, `denoise`, `export`, `fit`, `freeze`,
  `graphics`, `loop`, `overlay`, `pad`, `proxy`, `redact`, `sphere`, `stabilize`, `straighten`) left the conform to the encoder line's `-fps_mode cfr -r`, which let a frame fall
  up to about two frames behind its slot before it dropped one: on a 30 fps clip with frames
  dropped to an average of 27 fps, flashes came out 18 and 56 ms after their beeps and the picture
  ran 74 ms longer than the source's. The `fps` filter now takes the nearest frame for each slot,
  and on that clip each of those tools wrote every flash 18-19 ms after its beep, within half a
  frame (FFmpeg 6.1.1). `speedramp.py` and `freeze.py` inside the clip closed their graph on the
  source's nominal rate and let `-r` resample it (`speedramp.py`'s flash after a slowed segment
  came 74 ms late, 114 ms against the sound); they close on the delivered rate. `freeze.py` counted a VFR hold in average-rate frames spaced at the nominal rate (0.9 s of
  picture against 1 s of sound for `--hold 1`). `fit.py --method speed` puts its retimed picture
  back on the grid the same way (a 1.11x speed-up of a constant-rate clip showed each flash 50 ms
  late); with `--fps` it goes straight to the rate asked (a 2x speed-up of a 30 fps clip to
  `--fps 60` went through `fps=30`, keeping 60 of its 120 pictures, then `fps=60`). The rate
  comes first in a `-vf` that is a split/overlay or maskedmerge graph (`fit.py --fit blur` and
  `--pad-fill blur`, `export.py`'s pad with `--pad-fill blur` or a `--pad-color` with chroma),
  after any retiming: FFmpeg 6.1's overlay ends at its last frame's start, and an `fps` filter
  after it lost that frame (`export.py --preset reels --pad-fill blur` wrote 119 frames of a 4 s
  30 fps picture, `fit.py --fit blur --fps 60` 238 of 240, `--fit blur` on the 27 fps clip 107
  of 108). `speedramp.py` gives each segment the frames between its retimed ends on the whole
  output's grid and joins the picture and the sound by separate concats: each segment's own
  length rounded to the grid drifted, eight 0.5 s segments at 1x of the 27 fps clip ran 4.148 s
  and put the last flash, and its beep, at 3.630 s for 3.5. The joined picture's timestamps are
  then rebuilt from its frame count: FFmpeg 6.1.1's video-only concat gave a one-frame segment
  no length, and three of them in a row (`0-0.1:3`, `0.1-0.2:3`, `0.2-0.3:3` on a 30 fps clip)
  put the rest of the picture a frame before its sound. Not changed: `speedramp.py` puts
  its sound 21-40 ms early (atempo, also on a constant rate), a `freeze.py --at` inside a VFR
  gap writes the picture after the hold early, and `reverse.py` still shows a reversed VFR
  picture late (0.19 s on that clip); the three are filed as #523.
- **`overlay.py` places an `--image` or `--video` layer at the pixel its position names (#512).**
  `overlay` puts a layer on a 4:2:0 picture on the chroma grid, so `--position 11,13` drew the
  logo at 10,12, and a right-aligned, bottom-aligned or centred layer whose position came out odd
  moved one pixel left or up. The layer gets a transparent column or row where its position is
  odd and is overlaid at the even one before it, so its luma lands where asked; the chroma sample
  on that edge is shared with the pixel outside it. A dry run whose input does not exist yet
  plans the old graph (no size to compute the position from). `--text` was already exact. An
  `--image` that stores non-square pixels (a PNG's pHYs) is made square at its display aspect
  first, as a `--video` layer is: its position was computed from its displayed size while it
  was drawn at its stored one (a 100x100 PNG at SAR 2:1 drew 100 px wide at x=120 of a 320 px
  main for `--position top-right --margin 0`).
- **`fit.py --fit crop` keeps the edge or the centre `--crop-x`/`--crop-y` names (#512).** `crop`
  floored the computed offset to the chroma grid, so over an odd margin `--crop-x 1` kept a column
  of the margin and lost the source's last one, and a centred crop sat a pixel off. The scaled
  frame's margin is now a multiple of 4 (at most 3 px wider on the cropped axis) and the offset
  is computed to even, as `straighten.py --fit crop` does. An anchor whose offset is not even
  (`--crop-x 0.25` over a 36 px margin asks for 9 px) gets the even one nearest it, and a
  `notes` line names the axis, the offset asked and the one applied.
- **`render.py --export-timeline` sizes a one-clip sequence by the project's `fit` object
  (#506).** The render's fit stage reframes with the `fit` object's aspect, mode, sides and rate
  and takes the frame's only where it has none; the export read the frame alone, so frame 16:9
  with `fit` 1:1 rendered a square and exported a 16:9 sequence. A `fit.aspect` or `fit.fit`
  that fit.py refuses is refused by the export under its own name. A project of several clips
  is unchanged (its join is sized from the frame first; which of `frame` and `fit` wins there is
  deferred, see `docs/design-decisions.md`).
- fix: a VFR conform keeps the picture with its sound; odd overlay and crop positions land where asked; the timeline takes the fit object's frame (#525)

