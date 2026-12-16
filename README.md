# mocap-ts

[![CI](https://github.com/ellyseum/mocap_ts/actions/workflows/ci.yml/badge.svg)](https://github.com/ellyseum/mocap_ts/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/github/license/ellyseum/mocap_ts)](./LICENSE)
[![Node](https://img.shields.io/badge/node-%3E%3D20-brightgreen.svg)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178c6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org)

Video to BVH motion capture in pure TypeScript. It decodes a video file, frame directory or URL with ffmpeg, estimates body and hand keypoints with TensorFlow.js pose detection, smooths them, calibrates a skeleton to the subject, solves per-frame joint rotations with quaternion IK, and writes a `.bvh` file that Blender, Maya, MotionBuilder and other DCC tools import. The pipeline needs Node 20+ and ffmpeg; no Python or C++ toolchain.

---

## Why

Most open-source mocap pipelines (FrankMocap, VIBE, EasyMocap) carry heavy ML stacks, restrictive research licenses, or both. `mocap-ts` is built around three constraints:

1. **MIT-licensed end to end** — safe to use commercially.
2. **No native build step** — `pnpm install`, that's it. The only runtime deps are TensorFlow.js Node and a pose-detection model.
3. **Single language** — the entire pipeline (decode → estimate → smooth → IK → export) is TypeScript. The Python script in this repo is *only* for previewing output in Blender; it is not part of the pipeline.

## Pipeline

```
                ┌────────────┐    ┌────────────┐    ┌──────────┐    ┌──────────┐    ┌────────┐    ┌──────┐
  video / url → │ ffmpeg     │ →  │ pose       │ →  │ temporal │ →  │ skeleton │ →  │ IK     │ →  │ BVH  │
                │ (frames)   │    │ estimator  │    │ smoother │    │ calibrate│    │ solver │    │ writer
                └────────────┘    └────────────┘    └──────────┘    └──────────┘    └────────┘    └──────┘
```

| Stage | Module | What it does |
|---|---|---|
| Decode | `src/video/decoder.ts` | Calls ffmpeg to extract frames; supports local files, frame dirs, and URLs (yt-dlp) |
| Estimate | `src/pose/estimator.ts` | TF.js pose-detection (BlazePose / MoveNet style); 33-keypoint body + optional hands |
| Smooth | `src/pose/smoother.ts` | EMA smoother to suppress per-frame jitter |
| Calibrate | `src/skeleton/calibrate.ts` | Measures the subject's bone lengths and builds a calibrated skeleton |
| IK | `src/skeleton/ik.ts` | Solves per-frame local rotations from world keypoints with quaternion continuity |
| Export | `src/export/bvh.ts` | Writes a standards-compliant BVH file |

## Install

```bash
# Requires: Node ≥20, pnpm 9, ffmpeg, (optional) yt-dlp for URL inputs
git clone https://github.com/ellyseum/mocap_ts.git
cd mocap_ts
pnpm install
pnpm run build
```

> **System dependencies**
> - **ffmpeg** — `apt install ffmpeg` / `brew install ffmpeg`
> - **yt-dlp** (optional, for URL inputs) — `pip install yt-dlp` / `brew install yt-dlp`

## Usage

### CLI

```bash
node dist/cli.js --input video.mp4 --output dance.bvh
node dist/cli.js -i ./frames/                       # frame directory
node dist/cli.js -i https://www.youtube.com/watch?v=dQw4w9WgXcQ
node dist/cli.js -i video.mp4 --fps 30 --no-hands --smoothing 0.5 -v
```

| Flag | Default | Description |
|---|---|---|
| `-i, --input <path\|url>` | *required* | Video file, frame directory, or URL |
| `-o, --output <path>` | `<input>.bvh` | Destination BVH file |
| `-f, --fps <number>` | source fps | Frame extraction rate (1–240) |
| `--hands` / `--no-hands` | `--hands` | Include hand tracking |
| `-s, --smoothing <0-1>` | `0.7` | EMA smoothing alpha (0 = none, 1 = max) |
| `-v, --verbose` | off | Per-stage progress output |

### Programmatic

```ts
import { runPipeline } from 'mocap-ts';

await runPipeline({
  input: 'dance.mp4',
  output: 'dance.bvh',
  hands: true,
  smoothing: 0.7,
  verbose: false,
});
```

### Preview in Blender

`render_bvh.py` imports a BVH into Blender and renders it to image frames for visual QA.

```bash
blender -b --python render_bvh.py -- --input dance.bvh --output_dir frames/
```

## Development

```bash
pnpm run build       # tsc
pnpm test            # vitest run
pnpm run test:watch  # vitest watch mode
```

### Project layout

```
src/
├── cli.ts              # argv parsing + entry point
├── pipeline.ts         # end-to-end orchestration
├── video/decoder.ts    # ffmpeg + yt-dlp wrappers
├── pose/
│   ├── estimator.ts    # TF.js pose-detection
│   ├── smoother.ts     # EMA temporal smoothing
│   └── types.ts
├── skeleton/
│   ├── hierarchy.ts    # bone graph
│   ├── calibrate.ts    # subject-specific bone lengths
│   ├── mapping.ts      # keypoint → joint mapping
│   └── ik.ts           # per-frame IK solver
├── math/               # vector3, matrix, quaternion primitives
└── export/bvh.ts       # BVH writer

test/                   # vitest suites for math, smoother, mapping, IK, BVH, decoder, pipeline
render_bvh.py           # Blender preview script (not part of pipeline)
```

### Testing philosophy

Math and pure-function modules (`vector3`, `quaternion`, `smoother`, `bvh`, `mapping`) have unit tests against analytic ground truth. `pipeline.test.ts` exercises the orchestration layer with a stub estimator. CI runs the full suite on Node 20 and 22.

## Roadmap

- [ ] FBX export
- [ ] Multi-person tracking
- [ ] Confidence-weighted IK (drop unreliable keypoints)
- [ ] WebGPU backend for browser-side inference
- [ ] Foot contact detection + ground-locking

## License

[MIT](./LICENSE) © 2026 Jocelyn Ellyse / Ellyseum

---

By [Ellyseum](https://github.com/ellyseum). This repository does not accept outside contributions; issues are welcome.
