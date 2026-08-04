# Code Clipping

This project helps you turn a source clip into a clear build brief for Claude Code. It does not edit the footage itself. You provide a clip and a goal; it diagnoses the material and writes the exact request you can then give Claude Code to connect to the video and make the edit.

## How to use it

1. Install it as a Claude Code skill:

```bash
git clone https://github.com/phillipalcock/code-clipping.git ~/.claude/skills/code-clipping
```

2. Add the source clip to the project you are working in, or give Claude Code its exact file path.
3. Ask Claude Code:

```text
Read CLAUDE.md and the relevant steering files. Inspect [CLIP PATH].

I need a [TikTok / Reels / Shorts] clip for [AUDIENCE OR CAMPAIGN].
My goal is [views / follows / credibility / sales / campaign compliance].
Give me one best edit brief and a ready-to-paste request that I can use to have you build the edit afterwards. Do not edit the file yet.
```

4. Check the brief. If it is right, follow up with:

```text
Use the approved implementation request and make the edit now. Keep the source file untouched and export a new vertical MP4.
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
| `06-ready-to-build-request.md` | Turning the plan into a precise editing request |

## What a good brief contains

- The exact source section to use, with timestamps.
- The audience, promise, and first-second hook.
- A beat-by-beat edit map.
- Exact on-screen text; nothing invented or unsupported.
- Crop, captions, audio, visual treatment, and export requirements.
- A plain warning if the source footage is not good enough for the proposed idea.

The working principle is simple: choose the moment first; decorate it second.
