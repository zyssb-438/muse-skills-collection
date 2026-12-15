# Demo gallery

For a complete edit of spoken footage, follow the
[subtitled Reels walkthrough](../examples/reels-walkthrough.md).

The pictures come from `demos/footage/`: clips AI-generated with Google Veo (the people
and places in them do not exist) and a few shot on a phone. The sound is synthetic, so every pause
and level a demo measures is a fact of the build; a few demos (HDR10, a panorama, a frame sequence)
use a synthetic picture too. `reframe_talk`, `filler_en` and `pauses_en` use AI-generated speech.
Each "after" is produced by running one of this repo's scripts on its source. Rebuild the whole
gallery's material with:

```bash
python3 demos/build.py            # or: npm run demo
python3 demos/build.py --list     # what gets built
python3 demos/build.py --only captions_ja
```

The full-resolution `<name>_before.mp4`, `<name>_after.mp4` and side-by-side `<name>.mp4` land
in `demos/out/` (gitignored). Only the small previews are committed, and the build fails
if any of them exceeds 500 KB.

In every preview the left half is the input and the right half is what the command produced —
except where the burnt-in labels say otherwise, for a demo comparing two settings (a lossless
cut against an accurate one) rather than a before against an after.

This page is the index. Each demo's preview GIF, exact command and "Look for" note live in the
detail file for its section (see **Detail Files** at the end); open that file when you need the
command itself, not just what exists. The **Inspection** tools have no picture: they answer a
question instead of changing one, so the command is the demo.

Missing a feature you use? A `feat` PR is expected to add a demo to this index, its detail
file, and `demos/build.py` —
see [CONTRIBUTING.md](../CONTRIBUTING.md).

## Captions & text

Detail: [demos.detail-captions-text.md](../demos.detail-captions-text.md). The skill never
rewrites a caption to make it fit.

- **Burned-in captions (English)** — `caption.py`: plain-text cues become an SRT rendered by
  libass; outline and margin come from the flags.
- **Phrase-aware line breaks** — `caption.py --wrap phrase` vs `measured`: never breaks inside a
  word, never ends a line on an article or preposition.
- **Caption size fitted to the cue** — `caption.py --fit-size on` (TikTok, 2 lines): size drops
  until the whole sentence is on screen at once, above the 4.5%-of-frame-height floor.
- **Three subtitle tracks in one file** — `caption.py --mode mux`: en/ja/es SRTs as toggleable
  language-tagged streams, video/audio copied bit for bit, nothing burnt in.
- **Japanese captions** — `caption.py`: CJK face chosen per script automatically, no tofu.
- **Chinese captions** — `caption.py`: Han line breaking and font switch without a `--font` flag.
- **Korean captions** — `caption.py`: Hangul wins script detection even with Latin mixed in.
- **Arabic captions** — `caption.py`: right-to-left text shaped by libass, Latin fragments stay LTR.
- **Animated pop captions with karaoke** — `caption.py --animate pop --karaoke`: cue scales in,
  highlight colour walks word by word.
- **Emoji captions in colour** — `caption.py --emoji-assets` vs `--emoji mono`: one PNG per emoji
  cluster composited over the caption, ASS reserving the exact gap.
- **Hindi lower third, shaped** — `graphics.py --text-render ass`: Devanagari routed through
  libass; drawtext does not use harfbuzz on any build and mangles the matras.
- **Lower third** — `graphics.py --template lower-third`: name and role slide in and out, no asset.
- **Title card** — `graphics.py --template title`: centred title/subtitle fade over the opening.

## Picture — overlay, reframe, join

Detail: [demos.detail-picture-reframe-join.md](../demos.detail-picture-reframe-join.md).

- **Logo overlay with fade** — `overlay.py`: semi-transparent logo fades in at 0.5 s, out before
  the end; picture unchanged.
- **HDR10 to SDR** — `color.py --to-sdr --tonemap hable`: PQ/BT.2020 tone-mapped to BT.709.
- **16:9 to 9:16 by cropping** — `fit.py --aspect 9:16 --fit crop`: vertical frame cut from the
  centre, full height, sides lost.
- **Check a vertical crop for lost motion** — `fit.py --json` reports `crop_content_off_centre`
  and suggests a shift; `--crop-x 1` keeps the moving block, verdict `ok`.
- **A talking head made vertical (AI-generated footage)** — `fit.py --crop-x 0.27` places the
  9:16 frame on the speaker instead of cutting her face in half.
- **16:9 to 9:16 by padding** — `fit.py --fit pad --pad-fill blur`: whole frame kept, gap filled
  with a blurred copy.
- **Speed change to hit a duration** — `fit.py --duration 4 --method speed`: 8 s retimed to 4 s,
  pitch-corrected audio, JSON reports `large_speed_change` factor 2.
- **Reverse** — `reverse.py`: picture and audio run backwards.
- **Join with a cross fade** — `join.py --transition fade --duration 0.8`: 0.8 s dissolve.
- **Join through black** — `join.py --transition fadeblack`: cut dips to black instead of blending.
- **16:9 to 9:16 on a blurred background** — `fit.py --fit blur`: whole frame centred on a
  blurred, dimmed copy of itself, no crop, no black bars.

## Picture — cuts and timeline

Detail: [demos.detail-picture-cuts-timeline.md](../demos.detail-picture-cuts-timeline.md).

- **Lossless cut vs. accurate cut** — `cut.py` stream copy snaps to the nearest keyframe;
  `--accurate` re-encodes and starts on the frame asked for (2.05 s); `look.py --compare` proves it.
- **Cut out a range, keep the rest** — `cut.py --remove 2-4 --accurate`: drops the middle, joins
  what is left, finishes two seconds early.
- **Frame-exact cut, re-encoding only the ends** — `cut.py --smart` (1.3–6.6 s): only 1.3–2 s and
  6–6.6 s re-encoded to match the source; whole GOPs between are the source's own packets, verified
  before writing.
- **Lossless cut that starts where asked** — `cut.py --edit-list`: keeps the MP4 edit list hiding
  keyframe pre-roll (`start_snapped: false`, `stored_preroll_seconds`); a player ignoring edit
  lists shows the pre-roll.
- **Cuts that land on the beat** — `cut.py --snap beats`: start moves 30 ms to the nearest measured
  onset; tempo/beat list/confidence in JSON, refuses below `--min-confidence`.
- **Crop to an exact rectangle** — `crop.py`: literal 640×480 at x=320, y=120; refused rather than
  rounded if it does not fit.
- **Detect letterbox bars, then remove them** — `cropdetect.py` measures and prints the rectangle;
  `crop.py` cuts. Measuring and deciding stay two commands.
- **Pad the timeline with black** — `pad.py --start 1 --end 1`: the timeline grows, the frame does
  not (that is `fit.py --fit pad`).
- **Freeze frame under a title** — `graphics.py` title, then `freeze.py --at 2 --hold 1.5`: clip
  stops for 1.5 s, everything after pushed later, nothing lost.
- **Loop a short clip** — `loop.py --times 4`: 1.5 s clip repeated four times, seam not smoothed.
- **A seamless loop** — `loop.py --crossfade 0.4`: last 0.4 s fades into the first at every seam.
- **A still card dropped into the timeline** — `insert.py` makes a 2 s zoom/pan clip from one PNG;
  `join.py` cross-fades it between two shots.
- **Numbered stills into a clip** — `sequence.py`: 24 PNGs `frame_%04d.png` at 8 fps, frame list
  resolved and checked on disk before ffmpeg reads it.

## Picture — effects, colour, multicam

Detail: [demos.detail-picture-effects-colour.md](../demos.detail-picture-effects-colour.md).

- **Speed ramp** — `speedramp.py`: 2x, then 0.35x, then 1.5x in one pass, audio pitch-corrected.
- **Denoise** — `denoise.py --strength high`: hqdn3d takes grain out and softens fine detail.
- **Deinterlace** — `deinterlace.py --mode frame --parity tff`: yadif weaves combing back into
  progressive frames.
- **Stabilize shaky footage** — `stabilize.py`: vidstab two passes cancel jitter, 5% crop hides
  the edges smoothing exposes.
- **Straighten a tilted horizon** — `straighten.py --degrees -5 --fit crop`: scales up so rotated
  corners leave no gap, costing a thin border.
- **Redact a rectangle** — `redact.py --mode blur`: one region blurred, rest untouched; the
  rectangle is given — this tool finds no faces and no plates.
- **Remove a fixed logo** — `redact.py --mode delogo`: fills the box from surrounding picture;
  moving logos / inpainting out of scope, box sits 1 px inside the frame.
- **360 panorama to a flat view** — `sphere.py`: v360 maps 2:1 equirect to a rectilinear camera
  (yaw 40, pitch −10), the headset viewport baked into a file.
- **Green screen onto a generated background** — `background.py` draws the gradient plate from
  nothing; `overlay.py --chromakey` keys and composites the subject.
- **A graphic rendered as its own alpha layer** — `background.py --transparent` canvas,
  `graphics.py --keep-alpha` lower third (qtrle here, ProRes 4444 by default), `overlay.py` lays
  it over footage; the layer can go to an editor as it is.
- **Pieces of one layer at their own times** — `overlay.py --place 0-1.5@0.5 --place 4-5.5@3.5`:
  two ranges of one clip placed in one pass, hidden between.
- **Apply a .cube LUT** — `color.py --lut --lut-strength 1.0`: the file decides the look.
- **Primary colour correction** — `color.py --correct`: typed exposure/contrast/saturation/
  temperature/gamma values, not a look.
- **Broadcast legal levels** — `color.py --legalize bt709`: clamp before encoding on the 4:2:0
  picture (16–235 luma, 16–240 chroma), then the encoded file is measured; passes with up to 1%
  of a frame's samples out of range.
- **2x2 comparison grid** — `grid.py`: four clips letterboxed into cells, source name burnt into
  the corner, only input 0's audio carried.
- **B-roll cutaway** — `broll.py --at 2 --duration 3 --audio a`: picture cuts away, interview audio
  keeps running, output exactly as long as the A-roll.
- **Two cameras, one cut list** — `multicam.py --switch 0-2:0,2-4:1,4-6:0`: measures camera B's
  0.6 s offset by cross-correlation, aligns, cuts on the given ranges.
- **Crop centred on the measured motion** — `cropdetect.py --motion-centre` reports where motion
  sits per second and never picks a reframe; `crop.py` aims at the measured centroid.
- **Auto-switch to whichever camera is loudest** — `multicam.py --switch energy --min-shot 1`:
  auto-cuts to the loudest camera, respecting the minimum shot.

## Audio

Detail: [demos.detail-audio.md](../demos.detail-audio.md).

- **Filler words cut from real speech (AI-generated footage)** — `silence.py --filler --words …`:
  the "er" and "um" are gone, sentence plays straight through.
- **Pauses tightened, more room left after a sentence (AI-generated footage)** —
  `silence.py --sentence-min-silence --sentence-margin-tail`: 1.5 s sentence pauses shrink to
  0.4 s; an in-sentence pause keeps 0.15 s.
- **Silence removal** — `silence.py --threshold -35 --min-silence 0.4 --margin 0.1 --timemap …`:
  the timemap CSV says where each kept range sits in source and cut, to re-time subtitles.
- **Loudness normalisation to -14 LUFS** — `loudness.py -I -14 --tp -1`: brought up to level
  without clipping.
- **5.1 to stereo downmix** — `audio.py --downmix`: ITU-R BS.775 weights, centre/surrounds still
  audible, LFE dropped, nothing clips.
- **Music bed with ducking** — `audio.py --music … --duck --duck-amount 12`: bed drops 12 dB
  under speech, returns in the pauses.
- **Music bed placed at an exact time** — `audio.py --music-start 2`: music absent for the first
  2 seconds of the 8-second mix.
- **Faster at the same pitch, to an exact length** — `audio.py --tempo 1.25 --length-samples
  176400`: 1.25x at 44.1 kHz cut at exactly 4 s; `length_samples` counts written samples.
- **External mic aligned to the camera** — `sync.py --replace-audio`: measured offset and
  confidence printed; mic speech lands where the camera's does.
- **Audio rendered as a waveform video** — `waveform.py --style waveform`: showwaves draws the
  amplitude; the clip carries the same audio it draws.
- **Inspect a cut on the source and edited waveforms** — `cut.py --accurate` trim, then
  `waveform.py --at/--window` PNGs marking the cut on each timeline.
- **Audio episode as a shareable audiogram** — `background.py` plate, then `waveform.py --image
  --position strip --title … --text …`: title and burnt-in captions over the waveform; nothing
  downloaded, no cover art invented.
- **An accurate cut to Matroska audio** — `cut.py --accurate` to `.mka`, verified as FLAC audio.
- **Speech-aware silence removal keeps the breaths** — `silence.py --speech-aware`: its 0.12 s
  floor measures a 0.25 s breath but keeps it (shorter than `--min-silence`); only the real
  sentence-boundary pause is cut.
- **Korean filler words cut by the built-in list** — `silence.py --filler`: 음 and 어 removed,
  음악은 kept — a filler matches a whole word, never a prefix.

## Delivery & checks

Detail: [demos.detail-delivery-projects-inspection.md](../demos.detail-delivery-projects-inspection.md).

- **Reels export, then checked** — `export.py --preset reels --fit crop` makes the 1080×1920
  deliverable; `check.py --platform reels` reports row by row, exits non-zero on FAIL.
- **TikTok delivery template** — `render.py --template tiktok`: reframe, captions clear of
  TikTok's UI, loudness to −14 LUFS, export preset and platform check in one command.
- **Proxy vs. master, shown at the same size** — `proxy.py --width 320 --quality 34 --fps 12`:
  smaller on disk and cheaper to decode, not smaller on screen; the softness is the point.

## Projects & inspection

Detail: [demos.detail-delivery-projects-inspection.md](../demos.detail-delivery-projects-inspection.md).

- **Whole edit from one project file** — `render.py project.json --fast`, plus `--export-timeline`
  to `.otio` and `.xml`: clips, transition, captions and title card as JSON, one pass.
- **A keyed video layer in a project** — `render.py project_pip.json`: 16:9 reframed to 9:16 on a
  blurred background, green-screen clip keyed at the bottom; overlays run after fit, so
  `"scale": 540` is the full delivered width.
- **Contact sheet** — `look.py --tiles 4x3`: twelve timecoded frames in one PNG.
- **Scene detection into a highlight reel** — `scenes.py --highlights 2 --edl …` ranks scenes and
  writes ranges; `cut.py --segments` turns the proposal into a reel. Ranking is a proxy for
  interest, not a judgement of it.
- **Chapter marks written into the container** — `metadata.py --chapters … --title …`: streams
  copied bit for bit; chapter list read back with ffprobe.
- **Chapters proposed from measured structure** — `metadata.py --auto-chapters --from scenes`:
  timestamps from measured pauses/scene cuts, titles deliberately "Chapter 1..N" — the skill
  proposes where, the caller says what.
- **Shots labelled static / pan / motion** — `scenes.py --shots --json`: optical-flow proxy per
  shot, a measurement not an edit.

## Inspection

Detail: [demos.detail-delivery-projects-inspection.md](../demos.detail-delivery-projects-inspection.md).
No pictures here — each tool prints a table or JSON, or writes an HTML file.

- **probe.py** — duration, fps and VFR suspicion, frame size, codecs, pixel format and colour
  tags, audio channels and sample rate; `--compact` is one line per file.
- **verify.py** — runs the whole toolchain over your own files, PASS/FAIL per tool per file;
  synthetic fixtures cannot show what a real phone container does, this can.
- **batch.py** — one recipe over a folder with a content-hash cache; `--dry-run` prints what it
  would run, what it skipped as unchanged, and where each output lands.
- **check.py --content** — black frames, frozen frames, share of silence, short dropouts (20 ms–1 s
  digital silence with sound both sides), single-frame flashes, flat-colour first frame; first
  five times listed, a failing row names a fix.
- **check.py --levels** — counts luma/chroma samples outside legal range in every frame (bt709
  16–235 / 16–240, or EBU R 103 −1..103% luma), worst frame's time and min/max Y/U/V.
- **check.py --expect-changed** — frame-by-frame subtraction on a 32×18 grid: FAILs on a change
  outside the declared span, WARNs if the declared span did not change;
  `--expect-audio-changed` does the same for sound in 0.1 s windows.
- **report.py** — one self-contained HTML page: before/after contact sheets, loudness, platform
  check table and the exact commands.

## Detail Files

Each detail file holds the full demo entries for its section: preview GIF, exact command(s) and
the "Look for" / "No picture" note. Open one with `muse.read` when you need a demo's exact
command or preview, rather than from this index alone.

- `~/workspace/custom-skills/ffmpeg-skill/demos.detail-captions-text.md` — 13 caption/text demos
  (burn-in, wrap, fit-size, multitrack mux, ja/zh/ko/ar, pop karaoke, emoji, Hindi lower third,
  lower third, title card). Open for any caption or graphics-text command.
- `~/workspace/custom-skills/ffmpeg-skill/demos.detail-picture-reframe-join.md` — 11 picture demos
  (logo overlay, HDR10→SDR, 9:16 crop/pad/blur, crop check, talking head, speed-to-duration,
  reverse, join fade/fadeblack). Open for reframe or join commands.
- `~/workspace/custom-skills/ffmpeg-skill/demos.detail-picture-cuts-timeline.md` — 13 picture
  demos (lossless/accurate/smart/edit-list/beat cuts, remove range, exact crop, cropdetect, pad
  timeline, freeze, loops, insert still, frame sequence). Open for cut or timeline commands.
- `~/workspace/custom-skills/ffmpeg-skill/demos.detail-picture-effects-colour.md` — 19 picture
  demos (speed ramp, denoise, deinterlace, stabilize, straighten, redact/delogo, 360, green
  screen, alpha layer, overlay placement, LUT, correction, legal levels, grid, b-roll, multicam,
  motion-centre crop). Open for effects, colour or multicam commands.
- `~/workspace/custom-skills/ffmpeg-skill/demos.detail-audio.md` — 15 audio demos (filler words,
  pauses, silence removal, loudness, downmix, ducking/placed music bed, tempo, mic sync, waveform,
  audiogram, Matroska cut, speech-aware silence, Korean fillers). Open for any audio command.
- `~/workspace/custom-skills/ffmpeg-skill/demos.detail-delivery-projects-inspection.md` — 17
  demos: delivery (Reels export/check, TikTok template, proxy), projects (project render, keyed
  layer, contact sheet, scenes/highlights, chapters, shot labels) and inspection (`probe.py`,
  `verify.py`, `batch.py`, `check.py --content/--levels/--expect-changed`, `report.py`). Open for
  delivery, project or inspection commands.
