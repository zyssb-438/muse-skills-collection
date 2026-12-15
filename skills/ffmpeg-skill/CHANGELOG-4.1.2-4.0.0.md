# Changelog detail — 4.1.2 to 4.0.0

Full release notes for 4.1.2 down to 4.0.0, as originally published. The index is `CHANGELOG-4.x.md` and the curated current state is `CHANGELOG.md`; open this file with `muse.read` when you need the exact wording, PR number, or rationale of a specific change in 4.1.2–4.0.0. Automated notes often restate a change twice (prose, then the PR-title line).

## 4.1.2

_Automated release: version and notes generated from pull requests merged since 4.1.1._

- **A shortened name of a shared option is refused.** `freeze.py --time 3 --hold 1` ran: argparse read `--time` as `--timeout`, the run had a three second limit, the last frame was frozen and nothing said so. `--timeout`, `--overwrite`, `--dry-run`, `--plan`, `--progress`, `--fast`, `--json-brief` and `--output` are now spelled in full (`--over`, `--dry` and `--out` are refused, with the full name). A tool's own options keep the shortening (`caption.py --lang`).
- **More guessed names are answered.** 126 calls were written by an agent shown only each tool's name and one line about it; 27 ran. Of the 64 that used an option the tool does not have, the answer named the tool's own option for 33 before and 49 after: a hint now matches words with a hyphen or a space, leaves the shared options out, and fifteen help strings use the word people reach for (`--size`, `--resolution`, `--max-size`, `--padding`, `--framerate`, `--mode`). Forty of those calls join `docs/stumbles.jsonl` (78 lines).
- **The probe is a skill.** `.claude/skills/first-try-probe/SKILL.md` and `tests/first_try.py` hold the loop: a fresh agent writes calls blind, they are run with `--dry-run`, and each miss is taught and recorded.
- **A guessed option name is answered with the right one.** Every tool now adds to its usage error, for each `--flag` it does not have: its nearest option (`--treshold`: did you mean `--threshold`?), the options whose help uses the word (`straighten.py --angle`: `--degrees` mentions 'angle'; `fit.py --ratio`: `--aspect`), and the tools that do take a flag of that name (`export.py --width`: `fit.py` and others). It is said even when a required option is also missing, where argparse named only that one. `overlay.py --position` lists its names when one is wrong.
- **First-try stumbles are recorded and replayed.** `docs/stumbles.jsonl` holds each call an agent got wrong (what it typed, what came back, what was right, the class); a line marked `taught` is run by the tests and the tool's answer must name the way out. Five stumbles where the result is wrong and says nothing are listed as `open`.
- **Option names stop growing apart.** The names for an angle, a strength, a text size, a duration and the rest are decided (docs/design-decisions.md, "one name per meaning"). Nothing is renamed while the freeze holds; a test keeps a new option from taking an older name and a shared name from meaning two things. Twenty-four more wrong calls, each another tool's name for the same thing, are in the ledger and answered.
- fix: a shortened name of a shared option is refused, and more guessed names are answered (#643)

## 4.1.1

_Automated release: version and notes generated from pull requests merged since 4.1.0._

- **A guessed option name is answered with the right one.** Every tool now adds to its usage error, for each `--flag` it does not have: its nearest option (`--treshold`: did you mean `--threshold`?), the options whose help uses the word (`straighten.py --angle`: `--degrees` mentions 'angle'; `fit.py --ratio`: `--aspect`), and the tools that do take a flag of that name (`export.py --width`: `fit.py` and others). It is said even when a required option is also missing, where argparse named only that one. `overlay.py --position` lists its names when one is wrong.
- **First-try stumbles are recorded and replayed.** `docs/stumbles.jsonl` holds each call an agent got wrong (what it typed, what came back, what was right, the class); a line marked `taught` is run by the tests and the tool's answer must name the way out. Five stumbles where the result is wrong and says nothing are listed as `open`.
- **Option names stop growing apart.** The names for an angle, a strength, a text size, a duration and the rest are decided (docs/design-decisions.md, "one name per meaning"). Nothing is renamed while the freeze holds; a test keeps a new option from taking an older name and a shared name from meaning two things. Twenty-four more wrong calls, each another tool's name for the same thing, are in the ledger and answered.
- fix: a guessed option name is answered with the right one, and first-try stumbles are recorded and replayed (#642)

## 4.1.0

_Automated release: version and notes generated from pull requests merged since 4.0.1._

- **The review page has the site's ground.** Three soft glows sit behind the panels and the panels' corners are rounder (20px). The panels stay opaque, so the small type and the check results keep their contrast; the layout is unchanged.
- **The showcase is rebuilt from 1080p footage and plays in the page's language.** Nine clips AI-generated with Google Veo and three shot on a phone (stabilised, a night shot lifted and denoised, 60 fps slowed down) replace the four earlier ones: a talk laid out with its slides (side by side, picture in picture, a cutaway, a captioned vertical short), a pause removed, a green-screen composite in a new room, a levelled horizon, colour, and speed and reframing. The talk, the composite and the reel exist in English and Japanese, and the site plays the one for the language shown. `demos/showcase.py` builds all of it; `docs/showcase.md` has the commands and what the build showed.
- **The before/after gallery (`docs/demos.md`, the README's and the site's previews) is rebuilt on real pictures.** `demos/build.py` takes its pictures from `demos/footage/` in place of colour bars and fractals; the sound stays synthetic so the measured pauses and levels hold. The waveform previews are drawn as thin bars, the source in grey and the result in the brand green running to blue, and the loudness demo measures a real voice.
- **The site and the README show the review page**, with a screenshot made from real footage in each language and the three steps to call it and send a change back.
- chore(review): the review page has the site's ground (#641)
- docs: the showcase is rebuilt from twelve clips, and the site and README show the review page (#640)

## 4.0.1

_Automated release: version and notes generated from pull requests merged since 4.0.0._

- **The Pages site has the 4.0 look and a showcase.** The landing page is dark in every theme with glass surfaces, leads with `npx ffmpeg-skill setup`, and plays five videos made from four AI-generated clips (Grok Imagine) with the skill's tools only; `demos/showcase.py` builds them and `docs/showcase.md` lists the request and the exact commands.
- **Every logo and icon file is the current mark**, the plugin listing's icon and the Cursor plugin's logo included; the link preview image is the v4 card.
- **The review page's spacing is on a 4px grid.**
- **A release after a hand-bumped major is published again.** 4.0.0's section sat on top of this file with no `## Unreleased` above it, and the release job's bump step stopped on the missing heading, so the changes merged after 4.0.0 were not released. The step now writes the new section above the first version heading when there is no `## Unreleased`.
- fix(release): a release after a hand-bumped major is published again (#639)
- docs: the 4.0 look on the Pages site, a showcase of four edited clips, and current logo files (#637)

## 4.0.0

The third deliberate break (4.0.0). What changed and how to migrate: docs/contract.md, "What 4.0 changed".

### Added

- **A review page for a render project, for standalone use (#633).** `npx ffmpeg-skill review project.json --result run.json` (or `python3 scripts/_review.py`) writes a folder with an `index.html`: one editor-style screen for a computer (16:10, three columns) with the sources and their probe facts, the work steps in order, a viewer that plays the output (in a phone frame with the platform's safe area for a tall frame, as a plain monitor otherwise), a timeline with the clips, the caption cues and the sound's waveform, and every measured row against what was expected. Each element has a number (`S1` source, `C1` clip, `T1` caption, `A1` sound, `M1` marker, `R1` range, `P1` measurement, `#1` work step); pressing one adds a row to an instruction for the agent, and "Copy the instruction" gives the text to paste, with the project, the `render.py` command and one line per row. A work step lists every flag of its tool, read from the contract, and any of the 42 tools can be added as a new step. A caption's text and its line breaks are edited in a text box and go into the instruction (`\n` for a break). A clip's in, out and speed are edited in place and "Save project" saves the edited project; rendering it again is `render.py` as before. English, Japanese, Korean and Chinese. The page needs no network and runs nothing. It is not a contract tool and the MCP server does not list it, so a caller that owns the review (Velisa) never reaches it.

### Changed

- **The stability promise is split by tool.** `contract --json` gives each tool `stability`: the 12 core tools are `stable` (the 3.x promise, for the whole of 4.x), the other 30 `beta` (an argument or output key may change in a minor release after one minor in `deprecated`).
- Delivery templates include the applicable `check.py --content` rows by default (#575).
- **`export.py`'s platform presets meet the platform's loudness by default (#579).** A quiet source exported with `--preset reels` was delivered at about -56 LUFS with a warning; it is now corrected in the same call (-14.06 LUFS on that source, `loudness.normalized: true`). `--no-normalize` keeps 3.x's measure-and-report behaviour; `--normalize` is still accepted.
- Return a verification failure when a video delivery misses a required export property (#620).
- Ask for a duration method before making a large implicit retime in `fit.py` (#582).

- **Speech nobody named is no longer transcribed as English by an English-only model.** `caption.py --transcribe` and `silence.py --transcribe` under `--engine auto`, with no `--language` (`--filler-lang`), no detectable language and only an English-only Parakeet model able to run, used to transcribe anyway and add a note saying English was assumed: Japanese speech came out as English words, and the note was read after the captions were burned. The call is now refused before anything is transcribed or written (`kind: input`, `reason: english_only`, or `engine_failed` when a Whisper engine ran and failed), and the refusal names the flag. Name the language (`--language en` for English), install a Whisper engine for other languages, or give Parakeet a multilingual (v3) model. The warning `asr_language_assumed` and `silence.py`'s top-level `notes` are gone with it.

### Fixed

- **A normalised sound stays where its picture is.** `loudness.py`, and `export.py --normalize` (now the default for platform presets), played every sound after a stretch of digital silence about 89 ms late against the copied picture on FFmpeg 6.1, and cut as much off the end: loudnorm's output frames jumped in time while its samples ran on. The samples are restamped in order from the first one's time. A gap in the source's sound (from 10 ms) is filled with silence first, so the sound after it stays in place: the restamp closed such a gap, and each later sound played early by the gap's length.
- **`waveform.py --at` refuses a flag it would ignore.** `--fps`, `--silence-threshold`, `--quality`, `--fast`, `--preset`, `--codec`, `--hw` and the audiogram layout flags shape only the video output; with `--at`, which draws PNGs, they were accepted and did nothing. Each is now refused by name.
- **`fit.py --fit crop` no longer warns about motion spread over the whole frame (#630).** A 16:9 to 9:16 crop cuts 68% of the width, so evenly spread motion (a pan, handheld footage) always had more than half of it outside and raised `crop_content_off_centre`, suggesting the `--crop-x` already in use. The motion rule now asks for an excess of 0.15 over the discarded share, as the detail rule does, and the warning no longer names the anchor the run used.
- **A stream-copy join of AAC clips no longer lets the sound fall behind (#610).** `join.py --copy`
  played each later clip's AAC priming at its seam and carried each clip's sound past its picture
  into the next: on eight 4 s clips the beep came 32 ms later at every join (224 ms by clip 8) in
  `.mp4`, `.mov` and `.mkv` alike, and the result said `verified: true`. The delay is now predicted
  from each clip's priming and decoded sound length (it matched the measured delay at all eight
  clips), and a copy join whose sound would be more than 50 ms behind, or ahead (clips whose sound
  is shorter than their picture pull it 10.7 ms earlier per join), at any clip is refused
  (`join_copy_mismatch`, `details.aac_drift_ms`); two such clips still join, three do not.
- **A still image with a `%` in its name that is not a pattern can be used (#558).**
  `overlay.py --image 'a%20b.png'` (also `50%.png`, `insert.py`, `broll.py --insert`, `probe.py`)
  failed inside ffmpeg with "Option pattern_type not found". A still with a `%` in its name is now
  opened with `-f image2 -pattern_type none`, which reads a literal `%` and a `%d` name alike as
  the one file (measured on FFmpeg 6.1.1 for `.png` and `.jpg`).
- **A relative subtitle path with a colon works (#558).** `caption.py --srt ./a:b.srt` (and
  `d:e/c.srt`) burned in failed with "Protocol not found": the `./` was dropped before the path reached the
  subtitles filter. A relative path whose first segment has a colon is written `./...` in every
  filter option (subtitles, ass, LUT, font and text files).
- **An output extension FFmpeg has no muxer for is refused before ffmpeg runs (#558).**
  `-o weird.xyz` failed as `kind: ffmpeg` after a dry run that completed. It is `kind: input`,
  reason `output_extension_unknown`, dry runs included, judged by the installed build's own muxer
  list; an extension the build knows is never refused, and one outside the common ones costs a
  one-time lookup of about two seconds.
- **An input that is empty, a directory or not media says so (#558).** Reasons `input_empty`,
  `input_is_directory` and `input_not_media`, each with a hint, in place of ffprobe's raw lines
  with a memory address in them.
- **A file the user may not read is "permission denied", not "input not found" (#558).** Reason
  `input_permission_denied`, for a file behind a directory that cannot be searched and for an
  unreadable file, in a dry run too; `join.py`, `audio.py`, `render.py` and `verify.py` name it the
  same way, and `verify.py` no longer ends in a traceback on such a path.
- **`contract --json | head` no longer prints a traceback (#558).** `scripts/_contract.py` exits 0
  quietly when the reader of its output closes the pipe (README's quick start does this).
- **An input name starting with a dash is read as a file (#558).** `probe.py -- -report` and
  `-- -dash.mp4` failed in ffprobe, and `-report` left an `ffprobe-*.log` in the working
  directory. Such a name reaches ffmpeg and ffprobe as `./name`; the default output named after it
  is written too, and `verify.py` and `report.py` pass it on as a file.

