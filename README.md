# Code Clipping

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This project takes a source clip from inspection to a finished new export. It first diagnoses the material and gives you three practical edit ideas. You choose one or say `all ideas`, then it creates the chosen vertical edit automatically without touching the source file.

## Installation

```bash
git clone https://github.com/phillipalcock/code-clipping.git ~/.claude/skills/code-clipping
```

## Usage

1. Add the source clip to the project you are working in, or give Claude Code its exact file path.
2. Ask Claude Code:

```text
Read CLAUDE.md and the relevant steering files. Inspect [CLIP PATH].

I need a [TikTok / Reels / Shorts] clip for [AUDIENCE OR CAMPAIGN].
My goal is [views / follows / credibility / sales / campaign compliance].

Inspect the clip. Give me three edit ideas with exact source ranges, hook text, caption treatment, and transition choices. Do not edit it yet.
```

3. Choose a concept, then follow up with:

```text
Make option [1 / 2 / 3], or make all ideas. Keep the source file untouched and export new vertical MP4 files.
```

## Steering files

| File | Use it when |
| --- | --- |
| `00-core-workflow.md` | Every clip |
| `01-footage-diagnosis.md` | The clip needs selecting, trimming, or reframing |
| `02-hook-and-story.md` | You need a sharp opening and a complete short-form story |
| `03-captions-and-screen-design.md` | Text, captions, screen layout, or visual style matter |
| `04-format-library.md` | Selecting a repeatable edit format |
| `05-platform-and-delivery.md` | TikTok, Reels, Shorts, campaign rules, or export requirements |
| `06-ready-to-build-request.md` | Producing and verifying the approved edit |

## What a good brief contains

- The exact source section to use, with timestamps.
- The audience, promise, and first-second hook.
- A beat-by-beat edit map.
- Exact on-screen text; nothing invented or unsupported.
- Crop, captions, audio, visual treatment, and export requirements.
- A plain warning if the source footage is not good enough for the proposed idea.

The working principle is simple: choose the moment first; decorate it second.
