# ffmpeg-skill contract detail: delivery table and templates

Detail for `docs/contract.md`; part of the same contract.

## Delivery table and templates (1.14)

`scripts/_platforms.py` is the one table every delivery tool reads. Per destination
(`tiktok`, `reels`, `shorts`, `youtube`, `youtube-hdr`, `youtube-av1`, `x`, `linkedin`,
`facebook`, `podcast`, plus the `broadcast` / `custom` compliance targets):

| field | meaning |
|---|---|
| `frame` | `{w, h, aspect}` the destination is delivered at, or `null` for an audio-only one |
| `fps` | the frame rate a delivery is conformed to (`null`: leave the source's alone) |
| `spec` | `check.py`'s row values: `max_duration`, `aspects`, `min_height`, `fps_max`, `codecs`, `max_bytes`, `lufs`, `lufs_tol`, `tp`, `sdr_only` |
| `safe` | the fraction of the frame the app's own UI covers, per edge (`top`, `bottom`, `left`, `right`) |
| `caption` | caption defaults a template uses: `size` (fraction of frame height), `position`, `box`, `outline`, `animate` |
| `preset` | the `export.py` preset that writes this destination |
| `check` | the `check.py` platform a delivery is verified against |

It is an internal module (leading underscore), not a tool: the public tool count is unchanged.
`check.py`'s `SPECS`, `export.py`'s `PRESETS` (each platform preset's frame and duration cap)
and `export.py`'s `PLATFORM_OF` are all built from it, so the loudness `export.py --normalize`
targets, the frame it writes, the cap it trims at and the spec `check.py` enforces are one
value. Two presets deliberately differ from their destination's row and say so in the code:
`youtube4k` delivers to YouTube at 2160p, and no `youtube*` preset trims at YouTube's 12-hour
limit (`check.py` reports it instead). `_platforms.resolve()` is the one alias map -- 
`youtube-shorts`/`yt-shorts` = `shorts`, `yt` = `youtube`, `instagram`/`ig` = `reels`,
`twitter` = `x`, `fb` = `facebook` -- and `check.py --platform`, `export.py --preset`,
`caption.py`/`graphics.py`/`overlay.py --platform`, `look.py --safe` and
`render.py --template` all accept those spellings.

Added in 1.14, all additive: `export.py --preset tiktok|shorts|linkedin|facebook`
(real presets, not aliases of `reels`/`youtube`), `--preset youtube-hdr` (HEVC Main10 keeping
the source's HDR tags; `kind: input` on an SDR source) and `--preset youtube-av1`
(`kind: missing_tool`, `error.reason: encoder_missing`, when the build has neither SVT-AV1 nor
libaom; `kind: ffmpeg`, `encoder_list_unreadable`, when its encoder list could not be read at all,
which says nothing about the build); `caption.py --platform`
and `graphics.py --platform` / `--margin` and `overlay.py --platform` (margins from the safe
zone, an explicit `--margin`/`--position` wins); `look.py --safe NAME`; `fit.py --fit blur`; `report.py --pack`;
`graphics.py --template sticker|hook|meme`; and `render.py --template NAME INPUT`
(`--cues/--srt/--logo/--title/--brand/--chapters/--fit/-o/--write-project/--list-templates`),
which fills a `templates/<name>.json` project shipped with the skill. `--template all` or a
comma-separated list renders every named destination and writes a `<stem>_pack.md` table.
A project may carry `"template"` (the name it was filled from) and `"frame": {"fit": ...}`.

Shipped delivery templates set `check.content: true`. When the render reaches the check stage,
it runs `check.py --content`
on the written file in addition to its platform checks. Content rows only apply to present
streams. A FAIL verdict keeps the written file and returns `kind: verification` with the check
report. A template dry run that reaches the check stage reports `check_dry_run` and leaves
`check` null. To run only the
platform checks, use `--write-project` and set `check.content` to false before rendering.
When retrying after a failed content check, choose a new output or pass `--overwrite`
to intentionally replace the retained file.
Ordinary projects still enable content checks with their own `check.content` setting.

A `fit.py --aspect 9:16 --fit crop` result uses source-derived dimensions unless
width or height was requested. The Reels preset delivers 1080×1920. When a platform export returns
`loudness`, `loudness.normalized` records whether export ran the correction pass,
and `loudness.ok` records whether the delivered audio meets the target. An unreadable or
too-short reading has `loudness.ok: null`. A silent track is reported with `silent: true`
and receives no correction.
