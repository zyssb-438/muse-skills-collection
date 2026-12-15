# ffmpeg-skill contract detail: MCP relationship and pacing profiles

Detail for `docs/contract.md`; part of the same contract.

## MCP relationship

`mcp/server.py` is a transport. It holds no tool table and no schema of its own:

```
argparse parser  →  ToolSpec.input_schema  →  contract  →  MCP tools/list inputSchema
```

At start-up the server builds the ToolSpecs (`_contract.build(detect=False)`) and
derives each `tools/list` entry with `_contract.mcp_tool`: the name is the ToolSpec
name, `description` is the ToolSpec's own one-line description (unchanged from the
CLI's `--help` first line), the order is the contract's sorted order, and `inputSchema` is
`_contract.mcp_input_schema(ToolSpec)`. The structured-arguments note that explains how to
call a tool (`_contract.MCP_STRUCTURED_NOTE`) is server-wide, not per-tool: it is sent once,
in `initialize`'s `instructions` field, rather than appended to every description (1.20.0).
`tools/call` maps structured arguments to
argv with the ToolSpec's `mcp.positional` and `mcp.argument_exceptions`. A new
public script, a removed one, or a changed parser therefore changes the MCP surface
with no edit to `mcp/`; `tests/test_contract.py` proves this by copying the skill,
adding, removing and editing scripts, and reading `tools/list` again.

A `tools/call` request can opt in with `params._meta.progressToken` (string or
integer). `notifications/progress` echoes the token and carries a strictly
increasing notification count as `progress`. Its `message` reports the current
FFmpeg step's percent and estimated time remaining when the step knows its
duration, or media seconds processed otherwise. Each step has its own clock, so
the server omits an overall `total`. Updates arrive before the final response,
at most twice a second. Dry runs and calls without a token have no updates.

### Translation, and what JSON Schema cannot say

| ToolSpec.input_schema | MCP inputSchema |
|---|---|
| `properties.<dest>.type / enum / default / description / items` | copied as is |
| `properties.<dest>.cli`, `.common` | dropped (ffmpeg-skill-only keys) |
| `positional` | same properties, passed by name; description gets a `(positional N)` prefix |
| `required` | `required` of the structured branch |
| `mutually_exclusive` groups | `allOf: [{not: {required: [a, b]}} …]` for every pair |
| `one_of_required` groups | `anyOf: [{required: [a]}, …]` |
| raw `argv` compatibility | an `argv` array property; top-level `anyOf: [{required: [argv]}, <structured branch>]` |
| `additionalProperties: false` | kept |

Two things are documented rather than encoded, because JSON Schema has no way to
express them: when `argv` is present every other key is ignored (stated in the `argv`
description), and MCP has no notion of positional order, so positionals are named
properties whose order is only informative. `%(default)s` help interpolation is
already applied when the ToolSpec is built.

The `tools/list` document is deterministic (byte-identical across processes and
identical to the translation of `contract --json`), which the tests check.

No `inputSchema` lists `json` or `progress`: they are transport flags `mcp/server.py` sets
itself -- it appends `--json` for every tool but `look` and `probe` -- rather than arguments a
caller chooses. 1.10.0-1.26 listed them unless `FFMPEG_SKILL_MCP_LEAN=1`; 2.0 leaves them out for
good (see "What 2.0 changed"). A client that still sends either is not refused: the server maps
it like any other key.

### Annotations: read-only means it writes no file

Each `tools/list` entry carries MCP `annotations` (`_contract.mcp_annotations`). `readOnlyHint` is
true for the three tools that write no artifact: `probe`, `check` and `cropdetect`. On the CLI
they still take `--plan FILE` and `--overwrite` like every tool. Over MCP the two property names
stay in their `inputSchema` (3.x removes no property) with descriptions that say they are refused
or have no effect (`_contract.MCP_READ_ONLY_REFUSED`), and the server runs these three tools
with `FFMPEG_SKILL_READ_ONLY=1`. With that variable set, `--plan` is refused after argparse,
however a raw `argv` spells it (`kind: input`, `error.reason: read_only_plan_refused`), and no
file is written. Every other tool is annotated `destructiveHint: true`: none edits its input,
but with `overwrite` it replaces an existing file at its output or plan path, which MCP does not
count as an additive update. The hints are hints: a client must not treat them as a security
boundary.

### Default `tools/list` surface: core 12, opt-in for all 41

By default `tools/list` returns only the core dozen in `_contract.MCP_CORE_TOOLS` (`render`,
`look`, `caption`, `export`, `check`, `fit`, `cut`, `audio`, `loudness`, `graphics`, `silence`,
`probe`) rather than all 41, so a session doesn't pay context for 29 schemas it is unlikely to ever call
directly -- the set is the tools eval iterations 17-20's ground-truth `expect` lists actually name
most often across the corpus in `evals/agent_prompts*.json`. Every tool -- including the other 29
and the `crop` alias -- is still callable by name through `tools/call` regardless of what `tools/list` advertised; the
contract (`ffmpeg-skill contract --json`) still describes all 41 and the alias unconditionally. Set
`FFMPEG_SKILL_MCP_FULL=1` (anything but "" or `0`) in the server's environment to make `tools/list`
return all 41 (every tool but an alias), as every version before 1.18.3 returned every tool.

Set `FFMPEG_SKILL_MCP_TOOLS=probe,cut,fit,export,check` to advertise a named subset.
The server trims whitespace, ignores duplicate names and preserves contract order.
A blank value uses the default list. An unknown name or a nonblank list with no names
returns a `tools/list` error naming the setting. The full-catalogue setting takes
precedence. The same selection applies to `mcp/server.py --list`, which exits 2 for an
invalid selection. `tools/call` and `prompts/list` keep their existing behavior.

### `prompts` capability: five workflow recipes

Roadmap 1.20.0 "agent ergonomics": the server advertises `capabilities.prompts` in `initialize`
and answers `prompts/list` / `prompts/get` with five canned workflows an agent can ask for by
name instead of composing the individual tool calls itself: `reel`, `podcast`, `multicam`,
`delivery_check`, `hdr`. `prompts/list` returns each one's `name`, `description` and `arguments`
(from `_contract.MCP_PROMPTS`); `prompts/get {name, arguments}` fills the matching template and
returns one user-role text message naming the actual command lines to run and what to check
afterward -- the same facts SKILL.md's own request table states, addressed by workflow instead of
by request phrasing. A missing required argument is a JSON-RPC error (`prompts/get` never guesses
a path or a platform); an unknown prompt name is a JSON-RPC error too, distinct from "method not
found" since `prompts/get` itself is a real method.

A line on stdin that is not JSON is answered with a JSON-RPC parse error (`-32700`, `id: null`)
rather than dropped, so a client whose request was mangled does not wait for an answer that
never comes; a JSON value that is not an object, and a notification, still get no response.
An unknown method is `-32601`, any other handler error `-32000`. These are recipes, not new tool calls: every
command line a prompt names is one `tools/call` (or the CLI) can already run.

## Pacing profiles and the independent master gate

```sh
python3 scripts/silence.py reference-a.mp4 --extract-profile --references reference-b.mov -o editor.json
python3 scripts/silence.py interview.mp4 --profile editor.json --protect-ranges keep.json --dry-run
python3 scripts/silence.py interview.mp4 --profile editor.json --protect-ranges keep.json -o tight.mkv
python3 scripts/verify.py tight.mkv --source interview.mp4 --profile editor.json --protect-ranges keep.json --json
```

The profile file is a standalone `pacing-profile@1` object. Standard output includes it under
`profile`. For a preset, replace the path with `sns-short`, `youtube-talk` or `podcast-natural`.
Their target/maximum interior pauses are 90/180, 240/400 and 500/950 ms respectively.
`keep.json` is an array such as `[{"start_ms":1240,"end_ms":1510,"reason":"breath before answer"}]`.
Times always refer to the original input. Use the same ranges to allow intentional long pauses
during verification. A dry run decodes media, returns the full cut plan and leaves the destination untouched.
To save the reviewed cuts for execution, use
`silence.py interview.mp4 --profile editor.json -o tight.mkv --plan edit.json`, then
`render.py edit.json`. Replay checks the input fingerprints and the regenerated frame/sample map.
The apply report includes exclusive frame/sample ranges, durations before and after editing, time
saved, removal count and candidates for human review. Verification recomputes the plan from the
source rather than trusting the apply report. Apply runs this independent gate on a staged master before publishing it. A failed gate exits nonzero and leaves the destination untouched.

Analysis uses per-channel RMS in 10 ms windows after a speech-band filter, using the loudest
channel. The floor is the 10th percentile, bounded at −120 dBFS. The threshold is the floor
plus an offset estimated as one third of the gap from the floor to the 75th-percentile RMS, bounded to 6–18 dB (12 dB in the presets). The threshold is capped at −20 dBFS. Interior pauses supply the target median and maximum
p95. Each reference has equal weight: the final value is the median of the per-reference
estimates. The profile retains their medians, p95s, and ranges. Missing pauses fall back to
the talk policy and are labelled in `probe_meta.fallback_fields`. Continuous sound/high room
tone can resemble a music bed. The reasons and low confidence flag qualify the estimates.
`scdet` and integrated loudness are descriptive measurements. Unmeasurable loudness is null.
Removed source material, original join processing and asymmetric speech margins cannot be
observed in a finished reference. The profile identifies its policy fields, including the
one-third/two-thirds padding split. Editing does not normalize gain or introduce scene cuts.

The edit accepts one video and one audio stream. Times are relative to the first picture.
Common nonzero timestamps are rebased; earlier audio is trimmed and later audio padded on
that clock. Verification stages FFV1 + 32-bit PCM in Matroska. Request `.mkv` to keep that
master or `.mp4` for H.264/AAC delivery. Before publication the MP4 is checked for codecs,
dimensions, frame count and presentation times, channel count, sample rate and A/V duration.
Standalone MP4 verification reconstructs the master and compares decoded content with a
fresh delivery encode; use the same FFmpeg build and encoder for this check.
Measurements use temporary disk for decoded PCM.
Picture cuts snap inside detected silence on actual presentation timestamps, including VFR.
Short speech islands are kept. `merge_gap_below_ms` suppresses a neighboring removal when a
merge would swallow speech. The target padding is distributed according to the before/after
ratio. Frame granularity can prevent a requested silence limit; the gate reports the failure.

A zero-cross shift moves both audio boundaries by the same number of samples, minimizing the
worst channel jump within the search radius and preferring zero crossings on ties.
Micro-fades act on each side of internal joins only. The gate compares decoded frames and
PCM, measures silence and the loudest adjacent-sample change within ±2 ms of every join,
checks individual frame timestamps and the audio sample clock (1.01 ms container tolerance).
`max_boundary_sample_delta` uses full-scale units (opposite rails differ by approximately 2).
The click check is conservative and may flag a real transient. Review it before delivery.
