<h1 align="center">Genmo AI Pro - Text-to-Video Generation Suite for Windows 10/11</h1>

<p align="center"><i>Genmo AI Pro renders short video clips and animations from text prompts or still images on Windows 10/11. This page documents hardware requirements, render settings, CLI flags, and troubleshooting for creators building storyboards and social assets.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0969da?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Genmo AI Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://roy4794.github.io/genmo-ai-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Genmo AI Pro is a desktop generation client for short-form video. It wraps local inference and remote render queues behind a timeline editor, exporting MP4 and GIF clips typically 2 to 10 seconds long.

### What It Does

Accepts a text prompt or an imported still image and produces an animated clip through diffusion sampling. The output can be previewed frame-by-frame, retimed, or reseeded before export.

### Who It Is For

Motion designers, social media producers, and storyboard artists who need rapid visual prototypes without a full 3D pipeline. It suits creators who iterate on many short variants rather than a single long render.

### What Ships in the Build

The installer includes the editor, the local `genmo-cli.exe` helper, a bundled ffmpeg encoder, and default model manifests. Model weights are downloaded on first launch unless a local cache path is configured.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 |
| CPU | 6-core x86-64 | 12-core x86-64 |
| RAM | 16 GB | 32 GB |
| GPU or display | 8 GB VRAM, DirectX 12 | 16 GB VRAM, RTX 4070 or better |
| Storage | 30 GB free SSD | 100 GB NVMe SSD |
| Model cache | Remote render only | Local weights, 20 GB+ |

## Key Features

* **Prompt-to-Clip Render** , converts a single text prompt into a 2 to 10 second MP4 at selectable frame rates.
* **Image Animation** , drives motion from an imported still using depth and optical flow estimation.
* **Seed Pinning** , locks the noise seed so variants share composition while prompts change.
* **Batch Queue** , enqueues up to 50 prompt variants and renders them unattended overnight.
* **Frame Inspector** , scrubs individual frames and exports any frame as PNG.
* **Local or Remote Mode** , switches between GPU inference and a cloud render queue per project.
* **Encoder Presets** , targets H.264, HEVC, or animated GIF with bitrate caps per preset.
* **CLI Automation** , exposes the same render options through `genmo-cli.exe` for scripts.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\GenmoAIPro\config.json` | Main application settings and global defaults |
| `%LOCALAPPDATA%\GenmoAIPro\models\` | Cached model weights and manifests |
| `%LOCALAPPDATA%\GenmoAIPro\cache\frames\` | Intermediate frame buffers for in-progress renders |
| `%APPDATA%\GenmoAIPro\logs\` | Rotating session and render logs |
| `%PROGRAMDATA%\GenmoAIPro\presets\` | Machine-wide encoder and render presets |
| `%LOCALAPPDATA%\GenmoAIPro\projects\` | Default project file location and autosaves |

| Setting | Default | Notes |
|---|---|---|
| Render Mode | Local | Switch to Remote to offload inference |
| Default FPS | 24 | Applies to new projects, range 12 to 60 |
| Seed Behavior | Random | Set to Locked to reuse the last seed |
| Auto-Save Interval | 5 min | Range 1 to 30 minutes |
| Update Channel | Stable | Options: Stable, Beta |
| Log Level | Info | Options: Error, Info, Debug, Trace |
| Telemetry | Off | Opt-in usage metrics only |

## Engine Comparison

| Engine | Approx. Speed (720p, 4s clip) | VRAM Use | Output Quality | When to Pick |
|---|---|---|---|---|
| Local Turbo | 45 sec | 7 GB | Draft | Fast iteration on composition |
| Local Standard | 3 min | 11 GB | Final | Deliverable clips with detail |
| Remote Queue | 90 sec | 0 GB | Final | Low-VRAM machines, batch jobs |
| Remote Priority | 40 sec | 0 GB | Final | Deadline work, paid queue tier |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| New project | `Ctrl+N` |
| Open project | `Ctrl+O` |
| Save project | `Ctrl+S` |
| Start render | `Ctrl+Enter` |
| Cancel render | `Esc` |
| Next frame | `Right Arrow` |
| Previous frame | `Left Arrow` |
| Export current frame | `Ctrl+Shift+E` |
| Copy prompt to clipboard | `Ctrl+Shift+C` |
| Open CLI console | `Ctrl+`` ` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--prompt` | string | Text prompt for the render job |
| `--image` | file path | Source still image for animation mode |
| `--duration` | seconds | Clip length, 2 to 10 |
| `--fps` | integer | Frame rate, 12 to 60 |
| `--seed` | integer | Fixed seed for reproducible output |
| `--engine` | turbo, standard, remote | Select inference or render backend |
| `--out` | file path | Destination MP4 or GIF |
| `--batch` | file path | Text file of prompts, one per line |

```bash
genmo-cli.exe --prompt "slow dolly through neon alley" --duration 6 --fps 24 --engine standard --out clip.mp4
```

| Exit Code | Meaning |
|---|---|
| 0 | Render completed and exported |
| 2 | Invalid argument or missing prompt |
| 4 | Model weights unavailable |
| 5 | GPU out-of-memory during render |
| 8 | Remote queue rejected the job |

## Troubleshooting

### Render stalls at 0% with local engine

The GPU worker fails to initialize when another process holds the VRAM context.

1. Close browsers and any other GPU-accelerated apps.
2. Open Settings and confirm Render Mode is set to Local.
3. Lower output resolution to 720p and retry the render.
4. Check `%APPDATA%\GenmoAIPro\logs\` for the GPU allocation error line.
5. If it persists, switch Render Mode to Remote for that project.

### Image animation produces warped frames

Depth estimation fails on images with extreme aspect ratios or very low contrast.

1. Pre-crop the source image to a 16:9 or 1:1 ratio.
2. Increase contrast slightly before import.
3. Set the motion strength slider to 0.4 or lower.
4. Re-run with a fixed seed to compare against the previous attempt.

### CLI jobs exit with code 5 on large batches

VRAM exhaustion occurs when batch jobs run concurrently.

1. Add `--engine standard` only for single jobs, use turbo for batches.
2. Split the prompt file into batches of 10 lines.
3. Add a delay between invocations in your script.
4. Lower `--duration` or `--fps` to reduce the per-frame memory footprint.

### Remote queue returns code 8

The job payload is rejected when the prompt exceeds the queue size limit or the account tier is exhausted.

1. Shorten the prompt to under 500 characters.
2. Confirm your Active plan supports Priority renders.
3. Retry once with the Stable engine tier selected.
4. Review the job response log under `%APPDATA%\GenmoAIPro\logs\`.

## FAQ

### Does Genmo AI Pro store generated clips on its servers in Remote mode?

Remote renders are held temporarily for download and purged per the retention window shown in your account dashboard. Local renders never leave the machine.

### Can I import my own fine-tuned model weights?

Yes, if the weights match the expected manifest format. Place them under `%LOCALAPPDATA%\GenmoAIPro\models\` and refresh the model list from the settings panel.

### Why does the same seed produce different output across engines?

Each engine uses a different sampler pipeline, so the seed maps to different noise schedules. Keep the engine fixed when you need reproducible comparisons.

## Notes

Genmo AI Pro is a product of Genmo. Windows and DirectX are trademarks of Microsoft Corporation. Model names and engine tiers referenced here are the property of their respective owners.