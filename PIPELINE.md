# HyperFrames Embedded-Captions Pipeline

End-to-end pipeline for adding cinematic captions to talking-head videos using [HyperFrames](https://hyperframes.heygen.com) — matte occlusion, WhisperX transcription, and scene-parameterized DNA visual identities.

## Requirements

- [Bun](https://bun.sh) — package manager and build tool
- [ffmpeg](https://ffmpeg.org) — video processing
- [uvx](https://docs.astral.sh/uv/) — Python tool runner (for WhisperX transcription)
- Node.js 18+

## Setup

```bash
# 1. Install dependencies and build the CLI
bun install
bun run build   # builds all packages including packages/cli

# 2. Verify the CLI
node packages/cli/dist/cli.js --version
```

## Skill

The [`embedded-captions`](skills/embedded-captions/) skill ships with this repo. It adds cinematic captions to a single-subject talking-head clip using a 5-step pipeline:

```
prepare.sh → cinematic.json → make-cinematic.cjs → preview-frames.cjs → render-and-composite.sh
```

### DNA identities

| DNA | Scene fit | Blend |
|---|---|---|
| `ink` | Bright scenes (luma > 180), white offices, daylight | `multiply` — printed on the wall |
| `cream` | Dark/mid warm scenes | `screen` — glowing emergence |
| `editorial` | Introspective, fashion, poetic | Bodoni Moda, magazine elegance |
| `keynote` | Product launches, tech | Opaque white, dead-center |
| `loud` | Hype, sport, social | Anton + scene accent, slam |
| `neon` | Cyberpunk, nightlife, dark scenes | Electric-cyan sign, ignition |

Full catalog: [`skills/embedded-captions/CATALOG.md`](skills/embedded-captions/CATALOG.md)

## Example project: `crypto-intro`

A 30-second talking-head clip demonstrating the full pipeline with `ink` DNA on a bright white background.

**Scene analysis results:**
- Subject coverage: 49.2% · verdict: `EMBED`
- Background luma: 247 → washout risk → `ink` (multiply) selected
- Hero: `CRYPTOCURRENCY` at 11.3s · 44.9% occlusion · 0.28×h
- Output: 960×540 @ 30fps · 9.4 MB

### Run it

```bash
# 1. Pre-process (matte + transcribe + safe-zones — ~2 min)
bash skills/embedded-captions/scripts/prepare.sh crypto-intro

# 2. Compile composition
node skills/embedded-captions/scripts/make-cinematic.cjs crypto-intro

# 3. Preview frames (visual QA before render)
node skills/embedded-captions/scripts/preview-frames.cjs crypto-intro
# → inspect crypto-intro/preview/sheet.png

# 4. Render
bash skills/embedded-captions/scripts/render-and-composite.sh crypto-intro
# → crypto-intro/final.mp4
```

### Project files

| File | Description |
|---|---|
| `crypto-intro/source.mp4` | Source talking-head clip (960×540, 30fps) |
| `crypto-intro/cinematic.json` | Authored composition — DNA, planes, blocks |
| `crypto-intro/transcript.json` | WhisperX word-level timings |
| `crypto-intro/safe-zones.json` | Scene palette, hero bands, zone analysis |
| `crypto-intro/plan.json` | Compiled intermediate (generated) |
| `crypto-intro/index.html` | Rendered HTML composition (generated) |
| `crypto-intro/final.mp4` | Finished video with captions |

## Pipeline decision gate

Before running, verify your clip passes:

- [ ] Single speaker, no hard cuts (sample at 20 / 50 / 80%)
- [ ] Face clearly visible, > 3 seconds
- [ ] Has audio (WhisperX needs speech to transcribe)
- [ ] No burned-in captions or heavy text graphics
- [ ] Not busy handheld with fast motion (matte flickers)

Run `ffprobe <video.mp4>` and extract sample frames before starting.

## safe-zones verdicts

| Verdict | Meaning |
|---|---|
| `EMBED` | Subject leaves clean flanking zones — narration goes there, hero embeds behind |
| `FG` | Subject fills frame — use `caption_layer: "fg"` for narration |

## Timing gate

The render script enforces word timings against `transcript.json` (±80ms). Creative substitutions (display text ≠ transcript word) must normalize to the same string — e.g. `"text": "CRYPTOCURRENCY"` matches `"cryptocurrency?"` after punctuation stripping.

## License

HyperFrames is released under the [MIT License](LICENSE). The `crypto-intro` source clip is a trimmed excerpt used for pipeline demonstration only.
