# Deliberate behaviours (read before filing a bug)

Behaviours that look like defects on a first read but are decisions, each with its reason, where
it lives in code, and the test that pins it. An audit, a review bot or a contributor that finds
one should report it only if the rationale no longer holds — and then say which sentence in the
entry is wrong. Check an entry against the tree at the commit under review, not against this
index. Three review rounds on 2026-09-12 re-reported several of these; that is why this record
exists. When a decision changes, edit its entry in the same PR.

The 134 sections that used to fill this file now live, word for word and in their original
order, in the twelve detail files listed at the end. Decisions after the last of those sections
are one file each in [design-decisions.d/](design-decisions.d/), named by the date added; a new
decision is added there, never here or in a detail file (its README says how). Search all of it
together before calling anything a defect:

```sh
grep -rn WORD docs/design-decisions.md design-decisions.detail-*.md docs/design-decisions.d/
```

(run from the repository root). Entries are in the order they were added, and a later
entry — in a later detail file, or in `design-decisions.d/` — narrows or replaces an earlier
one; the later wording wins. That matters for the entries that record a step on the way: the
Python 3.9 and FFmpeg 5.x deprecations (detail 03 and 04) ended in the 3.0 floors (detail 01),
`veryfast` intermediates (detail 04) gave way to `superfast` in the next section, and several
defaults decided in 2.x only applied from 3.0. “Below/above” inside an entry means that
original order.

## The floors, as they stand

Python 3.10 and FFmpeg 6.1 are the floors (`_contract.MIN_PYTHON`, `_contract.MIN_FFMPEG`).
An FFmpeg older than 6.1 that reads as a release number is refused (`kind: missing_tool`,
`reason: ffmpeg_unsupported`); a git/vendor build whose age cannot be read is not. A Python
older than 3.10 is reported by `doctor` and skipped by the installer, not refused by the
tools. Python 3.10 itself is deprecated since 4.38.0 and 5.0.0 removes it
(`design-decisions.d/2026-11-30-838-python-3-10-deprecated.md`); until then it still works
and the floor stays 3.10. The reasoning is in detail 01 (3.0.0) and detail 03–04 (the
deprecations that led there).

## Rules that recur across the entries

These are the shape of the whole record, not a substitute for the entry that decides a case:

- **Nothing happens silently.** A skip, a substitution, a dropped stream, a changed default
  or a measurement that could not be made is named in the result (`notes`, `diagnostics`, a
  null with a reason), never left for the caller to infer. Detail 04 is the main statement;
  detail 06, 09 and 11 extend it.
- **A value the tool cannot honour is refused, in one place.** Out-of-range, contradictory,
  non-finite or ignored flag values fail as `kind: input` before work starts, rather than
  being clamped or quietly dropped. Detail 06–07 and 10.
- **A dry run measures for real and writes nothing.** Measurement passes run under
  `--dry-run`; only writes are skipped, a pending intermediate is named rather than faked,
  and `verify` ignores the flag and says so. Detail 01 and 07.
- **An existing output is refused without `--overwrite`, dry runs and side files included,**
  and the check is made again where the file is replaced, so a file another process put
  there during the run is never overwritten. Detail 01.
- **Colour is converted explicitly, never left to a build's negotiation.** BT.601 and RGB
  sources are converted to the BT.709 they are tagged with, drawn colours are drawn in that
  matrix, an untagged picture meeting a converted one is labelled, and a BT.2020-primaries
  stream takes the 10-bit HDR route even when its transfer is SDR (`hdr` is the signal;
  tools route on `bt2020_or_hdr`). Detail 01, 08, 10 and 11.
- **Time is placed on the frame or the sample it names.** Lengths, windows, starts and
  silences are not rounded to a millisecond the tool invented, both streams share one clock,
  and a length or silence is checked against a yardstick the tool did not make. Detail 04–07.
- **A check says what it compared.** `check.py --compare` takes a declared change scope
  (picture, then sound, then removed spans, then two projects), a copy is verified against
  what its keyframes allow, and a stream that ends early or decodes nothing fails. Detail
  04–06 and 11.
- **One name per meaning.** A guessed option name is answered with the real one, one `-o`
  writes one file, and an output is what its name says. Detail 10.
- **Timeouts protect an unattended agent, and 0 means off.** `FFMPEG_SKILL_TIMEOUT=0` (or
  `--timeout 0`) removes the limit on encodes and tool runs; the short read-only queries keep
  their 120 s ceiling. The outer ceiling is 4x the per-call limit plus 60 s. Detail 01.

## Detail Files

Each file holds its sections verbatim, in order, with the code location and pinning test in
every entry. Open the one whose subject matches the behaviour in question; when a search hit
lands in one, also check the later files and `design-decisions.d/` for a narrowing entry.

- [`../design-decisions.detail-01-foundations.md`](../design-decisions.detail-01-foundations.md) — open with `muse.read` when a timeout, dry-run, colour, output-file, argument or packaging behaviour looks wrong, or a 2.0/3.0 default or an external-review item is in question. Sections, in order: Time limits; Dry run; Colour; Outputs and files; Arguments; Process and packaging; Decided for 2.0 (issue #189 B), recorded in 1.x so the code moved toward them; 3.0.0 — the floors rise, and the cut defaults decided for 3.0 apply; External review, 2026-09-14 (1.17.0); External review, 2026-09-13.
- [`../design-decisions.detail-02-text-throughput-gpu.md`](../design-decisions.detail-02-text-throughput-gpu.md) — open with `muse.read` when visible text, long-form delivery, throughput, editor handoff, caption visibility, a bad/silent/short input, a plain join, or GPU encoding. Sections, in order: 1.15.0 — text people can see; 1.16.0 — long-form delivery; 1.17.0 — throughput; 2.1.0 — handing the cut to an editor; 2.3.0 — captions that can be seen; 2.2.4 — the first bad input, named; 2.2.6 — silence is reported, not verified; 2.3.0 — short, repeated and silent inputs; 2.4.1 — a plain join keeps its picture; 2.6.0 — the GPU.
- [`../design-decisions.detail-03-speech-cuts-geometry.md`](../design-decisions.detail-03-speech-cuts-geometry.md) — open with `muse.read` when the second speech engine, what a cut reports, displayed-frame geometry, an accurate cut's start, delogo, a project video layer, FFmpeg 8.0.1, or doctor's advisory. Sections, in order: 2.7.0 — a second speech engine; 2.8.0 — cuts that say what they did; 2.10.7 — geometry uses the displayed frame; 2.10.5 — an accurate cut starts its picture at 0; 2.10.5 — a fixed logo comes off with redact.py --mode delogo; 2.10.0 — a video layer in a project; 2.10.9 — FFmpeg 8.0.1 (Ubuntu 26.04); 2.10.9 — doctor's FFmpeg advisory and the Python 3.9 deprecation.
- [`../design-decisions.detail-04-nothing-silently.md`](../design-decisions.detail-04-nothing-silently.md) — open with `muse.read` when anything happening silently, a deprecation, an intermediate preset, a check.py row, filler words, a length/silence yardstick, join/copy/remove, compare, export limits/repair, or incomplete indexed input. Sections, in order: 2.11.0–2.12.0 — nothing happens silently; 2.14.0 — the FFmpeg 5.x deprecation; 2.15.0 — render.py's intermediate stages encode with veryfast; 2.16.0 — intermediates at superfast, not ultrafast; 2.17.0 — check.py --content's dropouts row; 2.17.2 — cut.py fades the sound at every --segments join it re-encodes; 2.17.4 — a non-ASCII font path on Windows; 2.18 — results carry the VDC paper's co-reported items; 2.19.0 — filler words in Korean, Chinese, Russian, Dutch, Polish and Turkish; 2.20 — a length or a silence is checked against a yardstick the tool did not make; 2.21.1 — a stream that ends early or decodes nothing fails the check; 2.22 — silence.py says where it cut, and where to listen; 2.23 — check.py --content's flashes and first-frame rows; 2.24 — join.py --copy and cut.py --remove; 2.24 — output identity and check.py --compare; 2.24 — export.py --max-mb; Incomplete indexed input stops a media write (#470); 2.24 — export.py --repair.
- [`../design-decisions.detail-05-clock-geometry-alpha.md`](../design-decisions.detail-05-clock-geometry-alpha.md) — open with `muse.read` when audio/video clock drift, square pixels or geometry, delivery masters, broadcast legal levels, alpha, a smart cut, or what an output lost from its source. Sections, in order: 3.1.5 — both streams on one clock (#409); 3.1.5 — square pixels, and the geometry audit (#411); 3.1.7 — the same mechanisms, where the earlier fixes did not reach (#414); 3.1.8 — earlier fixes, where they had not reached (#415); After 3.1.8 — delivery masters (#417–#423, review of #430); After 3.2.1 — broadcast legal levels, measured; After 3.2.2 — the alpha path beyond export (#433); After 3.2.1 — a smart cut that re-encodes only the partial GOPs; After 3.2.3 — what the output lost from its source is said (#401).
- [`../design-decisions.detail-06-compare-scope-audits.md`](../design-decisions.detail-06-compare-scope-audits.md) — open with `muse.read` when a plugin install, check.py --compare change scope (any phase), content-check rows, the protocol allow-list, join's crossfade default, non-finite numbers, MCP registry/annotations, platform limits, or sample/millisecond timing. Sections, in order: After 3.2.3 — two reports from outside (#436, #437); After 3.2.3 — what a plugin install copies, and what it leaves out; After 3.3.0 — a declared change scope for `check.py --compare` (#439); After 4.8.3 — a declared change scope for sound: `--expect-audio-changed` (#442 phase 2); After 4.12.0 — a cut checked against the reference with its spans taken out: `--expect-removed` (#442 phase 3); After 4.16.0 — the change scope read from two render.py projects: `--compare-project` (#442 phase 4); After 4.13.0 — dropped and repeated frames in `check.py --content` (#574); After 4.14.0 — an FFmpeg the test suite does not run is said, not refused (#556); After 4.14.0 — a timed zoom on video (#647); After 4.14.0 — a protocol allow-list on every input and FFMPEG_SKILL_ROOTS (#572); After 4.17.0 — join.py joins without a crossfade by default (#681); After 3.3.0 — non-finite numbers are refused in one place; After 3.4.3 — the MCP Registry entry is published by the release, not by hand; After 3.6.0 — a fold-down, a tone map and an overlay keep the source's levels and depth; After 3.6.0 — MCP annotations and argument values (audit A9, A10); After 3.6.3 — a tagged version npm never got is finished by dispatch, on its tag (#448); After 3.7.0 — a platform's upload limits are guidance (#485); After 3.8.0 — a length that is not stated, and sound trimmed to the sample (#491, #493); After 3.8.1 — a length or a silence between two milliseconds (the siblings of #493); After 3.8.3 — the millisecond in fit.py, broll.py and sync.py, and where it changes nothing (follow-ups of #470).
- [`../design-decisions.detail-07-audit-3-8.md`](../design-decisions.detail-07-audit-3-8.md) — open with `muse.read` when an unhonourable flag value, what a dry run decodes, render/batch/sequence, captions/text drawing, compositing/time/edge inputs, a frame/sample window, a cut point, or audio/sync/multicam/scenes/waveform. Sections, in order: After 3.8.5 — a flag value the tool cannot honour is refused (audit group: out of range, contradictory, ignored); After 3.8.6 — the contract says what a dry run decodes, and a pending input has no length (#466); After 3.8.7 — render.py, batch.py and sequence.py, the audit's remaining findings (#458); After 3.8.8 — four old grouped issues, item by item (#402, #403, #404, #429); After 3.8.9 — captions and text drawing (audit #457, #505); After 3.8.10 — compositing, time and edge inputs (#460, #461); After 3.8.11 — a window, a start or a length on the frame or the sample it names (#470's open items); After 3.8.12 — audit #462: where cut.py, the smart cut and silence.py cut; After 3.8.12 — issue #459: audio, sync, multicam, scenes and waveform.
- [`../design-decisions.detail-08-frame-colour-shared.md`](../design-decisions.detail-08-frame-colour-shared.md) — open with `muse.read` when frame size, colour tags, delivery limits, verify's outputs, tests/CI/distribution/site, odd positions, CFR conform, shared code, the MCP server, side inputs, or a brand colour. Sections, in order: After 3.8.13 — frame size, colour tags, delivery limits and verify's outputs (#463, #464); After 3.8.13 — tests, CI, distribution and the site (#467); After 3.8.14 — odd positions, the CFR conform and the timeline's aspect (#512, #506); After 3.8.16 — shared code and the MCP server (#465); After 3.8.17 — leftovers of the old grouped issues (#510); After 3.8.18 — side inputs as outputs, the blurred pad's chroma and sequence's frames (#522, #527, #529); After 3.8.19 — a brand colour that starts with a digit (#535).
- [`../design-decisions.detail-09-decided-vfr-cache.md`](../design-decisions.detail-09-decided-vfr-cache.md) — open with `muse.read` when a #510 decided item, variable-frame-rate sources, a multi-clip timeline, streams kept or dropped, a still where a clip is expected, fit placement, or a cache. Sections, in order: After 3.8.20 — the decided items of #510; After 3.8.21 — variable-frame-rate sources in reverse, speedramp and freeze, and the timeline of several clips (#523, #526); After 3.8.22 — streams kept: a late-starting sound, audio-only extensions and subtitle tracks (#515, #517, #520); After 3.8.23 — a still where a clip is expected, RGB input to stabilize, and where fit puts the picture (#531, #519); After 3.9.0 — caches read in a dry run and stored after the inputs changed (#540); After 3.9.1 — a variable-frame-rate cut lays its grid from its start; a hold or pad at the start keeps its last frame (#538).
- [`../design-decisions.detail-10-extensions-hdr-names.md`](../design-decisions.detail-10-extensions-hdr-names.md) — open with `muse.read` when an audio-only extension or a still given to export/join, timeline size, a refused stream, output identity, HDR/BT.2020 RGB, setup, file names, an unusable input, the review page, option naming, a numeric range, or one file per -o. Sections, in order: After 3.9.2 — audio-only output extensions, and a still given to export or join (#517, #531); After 3.9.3 — the timeline of several clips takes its size from fit (#526); After 3.10.0 — a refused stream costs only itself, and an output is what its name says (#539); After 3.10.1 — an HDR or BT.2020 RGB source is made YUV with the matrix its line tags (#544); After 3.14.1 — `npx ffmpeg-skill setup`, one command for a new machine; After 3.13.2 — file names and unusable inputs (#558); 4.0.0 — a review page for standalone use (#633); After 4.1.0 — one name per meaning, and a guessed name is answered; After 4.1.2 — a number outside what its option takes is refused in one place (#645); After 4.2.1 — one file per `-o` (#562); After 4.2.2 — the answer is a command, and three options by request.
- [`../design-decisions.detail-11-aac-audio-review.md`](../design-decisions.detail-11-aac-audio-review.md) — open with `muse.read` when AAC coder naming, bars, a frame's pixels, child stdin, a small frame, a null substitution, a result's first line, a defect guard, J/L cuts, HDR RGB matrix, several audio tracks, where drawing happened, copy verification, word-timed cuts, review materials, house encoder settings, crop in fit, the change floor/grid, or subtitle digits. Sections, in order: After 4.3.0 — the AAC coder is named from FFmpeg 9.1 on (#659); After 4.3.3 — a picture that is mostly bars is said, not changed (#665); After 4.3.4 — a frame to look at is the source's pixels; After 4.3.4 — no child is given the caller's stdin (#664); After 4.3.4 — a small frame is said, and an enlargement is Lanczos (owner's request); After 4.4.1 — an unmeasured substitution is null (#663); After 4.4.1 — the first line of a result is for a reader; After 4.5.1 — a class that keeps coming back gets a guard; After 4.5.2 — J-cut and L-cut in join.py; After 4.6.1 — an HDR RGB source gets the matrix its line tags (#559); After 4.6.5 — several audio tracks in one file (#420); After 4.8.0 — where caption, overlay and graphics drew (#547); After 4.8.0 — a copy is verified against what its keyframes allow (#620); After 4.8.3 — word-timed cuts in cut.py (#449); After 4.16.0 — materials for a review page: joins to listen to, and the crop window as data (#581); After 4.16.0 — house encoder settings (#576); After 4.18.0 — crop.py folded into fit.py (#683); After 4.19.0 — the change floor surveyed across encoders, and a finer grid: `--change-grid` (#442); After 4.20.1 — a caller's subtitle times, colours and LUTs are read in 0-9 (#765).
- [`../design-decisions.detail-12-preview-template-brief.md`](../design-decisions.detail-12-preview-template-brief.md) — open with `muse.read` when a whole-project preview or a clip's decisions, a template render, an ordinary edit asking for the brief, SKILL.md rows, FLV or packet lengths, a #696 item, or scenes.py --find. Sections, in order: After 4.18.0 — a preview of the whole project, joins of a cut to listen to, and each clip's decisions (#581); After 4.20.0 — a template render is encoded once (#357); After 4.18.0 — an ordinary edit asks for the brief document (#682); After 4.17.0 — SKILL.md keeps only the rows a model needs (#687); After 4.18.0 — FLV is refused for B-frame video, and NUT, FLV and MPEG-TS lengths are read from packets (#762); After 4.19.0 — the items of #696 closed here; After 4.17.0 — when a word is said: scenes.py --find (#692).
- [`design-decisions.d/`](design-decisions.d/) — open with `muse.read` for every decision
  after detail 12's last section (one file per decision, date-named, currently 28 files
  including its README): among them one-file-per-decision itself, the Python 3.10
  deprecation, NVENC off macOS, caption delivery on a phone capture, a moving crop window,
  parametric EQ / band levels / true-peak limiting / gain envelopes / pan, a started bed's
  clock, safe zones, an xmeml timeline, side files written like outputs, and unread options.
  This is where a new decision goes.
