# Demo gallery — delivery, projects, inspection

Detail for the [demo gallery](docs/demos.md), which states how to read the previews. Commands run from the repository root; previews are the committed GIFs in `docs/demos/`.

## Delivery & checks

### Reels export, then checked

![Reels export, then checked](docs/demos/export_reels.gif)

```bash
python3 scripts/export.py demos/out/fixtures/motion.mp4 --preset reels --fit crop -o demos/out/export_reels_after.mp4
python3 scripts/check.py demos/out/export_reels_after.mp4 --platform reels --json
```

**Look for:** One command produces the 1080x1920 deliverable; check.py then reports the spec row by row and exits non-zero on a FAIL.

### TikTok delivery template

![TikTok delivery template](docs/demos/template_tiktok.gif)

```bash
python3 scripts/render.py demos/out/fixtures/motion.mp4 --template tiktok --cues demos/out/fixtures/cues_en.txt --fast -o demos/out/template_tiktok_after.mp4
```

**Look for:** One command turns the master into the 1080x1920 deliverable: reframe, burned-in captions kept clear of TikTok's own UI, loudness to -14 LUFS, the tiktok export preset and check.py's platform rows.

### Proxy vs. master, shown at the same size

![Proxy vs. master, shown at the same size](docs/demos/proxy.gif)

```bash
python3 scripts/proxy.py demos/out/fixtures/mandel.mp4 --width 320 --quality 34 --fps 12 -o demos/out/proxy_after.mp4
```

**Look for:** Both halves are scaled to the same cell, which is the honest comparison: the proxy is smaller on disk and cheaper to decode, not smaller on screen. The softness is the point of it.

## Projects & inspection

### Whole edit from one project file

![Whole edit from one project file](docs/demos/render_project.gif)

```bash
python3 scripts/render.py demos/out/fixtures/project.json --fast
python3 scripts/render.py demos/out/fixtures/project.json --export-timeline demos/out/render_project_timeline.otio
python3 scripts/render.py demos/out/fixtures/project.json --export-timeline demos/out/render_project_timeline.xml
```

**Look for:** Clips, a transition, captions and a title card described as JSON and rendered in one pass.

### A keyed video layer in a project

![A keyed video layer in a project](docs/demos/render_pip.gif)

```bash
python3 scripts/render.py demos/out/fixtures/project_pip.json --fast
```

**Look for:** The 16:9 master is reframed to 9:16 on a blurred background, then a green-screen clip is keyed and composited at the bottom. The overlays stage runs after fit, so "scale": 540 is the full width of the delivered frame.

### Contact sheet

![Contact sheet](docs/demos/contact_sheet.gif)

```bash
python3 scripts/look.py demos/out/fixtures/mandel.mp4 --tiles 4x3 --width 960 -o demos/out/contact_sheet_sheet.png
```

**Look for:** Twelve timecoded frames in one PNG: the fastest way to confirm an edit landed where it should.

### Scene detection into a highlight reel

![Scene detection into a highlight reel](docs/demos/scenes_highlights.gif)

```bash
python3 scripts/scenes.py demos/out/fixtures/shots.mp4 --highlights 2 --min-scene 1 --edl demos/out/scenes_highlights_picks.txt
python3 scripts/cut.py demos/out/fixtures/shots.mp4 --segments 0.00-2.00,2.00-4.00 --accurate --preset veryfast -o demos/out/scenes_highlights_after.mp4
```

**Look for:** scdet finds the hard cuts, scenes.py ranks the scenes and writes the ranges as an EDL, and cut.py --segments is what turns that proposal into a reel. The ranking is a proxy for interest, not a judgement of it.

### Chapter marks written into the container

![Chapter marks written into the container](docs/demos/metadata_chapters.gif)

```bash
python3 scripts/metadata.py demos/out/fixtures/mandel.mp4 --chapters demos/out/fixtures/chapters.txt --title 'Demo episode' -o demos/out/metadata_chapters_tagged.mp4
```

**Look for:** Nothing in the picture changes -- every stream is copied bit for bit. The right half is the chapter list read back out of the file with ffprobe and drawn as the timeline strip a player would show.

### Chapters proposed from measured structure

![Chapters proposed from measured structure](docs/demos/metadata_auto_chapters.gif)

```bash
python3 scripts/metadata.py demos/out/fixtures/shots.mp4 --auto-chapters --min-chapter 1 --from scenes -o demos/out/metadata_auto_chapters_auto.mp4
```

**Look for:** The left strip is the file with no markers; the right is the same file after --auto-chapters, whose timestamps come from the measured pauses and scene cuts and whose titles are deliberately 'Chapter 1..N' -- the skill proposes where, the caller says what.

### Shots labelled static / pan / motion

![Shots labelled static / pan / motion](docs/demos/scenes_shots.gif)

```bash
python3 scripts/scenes.py demos/out/fixtures/shots.mp4 --shots --json
```

**Look for:** scenes.py --shots measures an optical-flow proxy per detected shot and reports a label for each -- a measurement, not an edit. The strip shows the three shots in the fixture with the labels actually returned.

## Inspection

Each tool prints a table, a JSON document or writes an HTML file; the command is the demo.

### probe.py

```bash
python3 scripts/probe.py demos/out/render_project_after.mp4 --compact
```

**No picture:** duration, fps and VFR suspicion, frame size, codecs, pixel format and colour tags, audio channels and sample rate -- one JSON document, or one line per file with --compact.

### verify.py

```bash
python3 scripts/verify.py ~/Footage --quick --report verify.md
```

**No picture:** runs the whole toolchain over your own files and prints a PASS/FAIL table, one row per tool per file. Synthetic fixtures cannot show what a real phone container does; this can.

### batch.py

```bash
python3 scripts/batch.py ~/Footage --recipe batch.json --dry-run
```

**No picture:** applies one recipe to a folder with a content-hash cache, printing what it would run, what it skipped as unchanged, and where each output lands.

### check.py --content

```bash
python3 scripts/check.py final.mp4 --platform youtube --content
```

**No picture:** adds content rows to the platform check: black frames, frozen frames, the share of silence, and short dropouts (digital silence for 20 ms to 1 s with sound on both sides, the mark of lost audio at a join), single-frame flashes (one frame unlike both of its neighbours) and a first frame of one flat colour. The dropouts and flashes rows list the first five times; a row that does not pass names a fix.

### check.py --levels

```bash
python3 scripts/check.py spot.mxf --platform broadcast --levels ebu-r103
```

**No picture:** counts the luma and chroma samples outside the legal range in every frame (bt709 16-235 / 16-240, or EBU R 103's -1..103 % luma) and adds a legal levels row with the worst frame's time and min/max Y/U/V; the JSON has the shares per window. color.py --legalize clamps after the 4:2:0 conversion and measures the file it wrote the same way -- a change no preview would show, which is why it is a number here and not a GIF.

### check.py --expect-changed

```bash
python3 scripts/check.py new.mp4 --platform custom --compare old.mp4 --expect-changed 12-18
```

**No picture:** after a small re-render, says whether anything changed outside the span the edit was meant to touch: both pictures are subtracted frame by frame on a 32x18 grid, and a change_scope row FAILs with the time and place of a change nobody declared, WARNs when the declared span did not change, and FAILs when the two files could not be compared. A 200x60 box on a 1080p frame leaves the whole-frame SSIM above 0.99; this row finds it. --expect-audio-changed 12-18 does the same for the sound: 0.1 s windows of the difference of the two decoded tracks, an audio_change_scope row, and an untouched AAC re-encode at 64 kbps or more is not a change.

### report.py

```bash
python3 scripts/report.py --before raw.mov --after final.mp4 -o report.html
```

**No picture:** a single self-contained HTML page: before/after contact sheets, loudness, the platform check table and the exact commands. It is a file to open, not a picture to embed here.
