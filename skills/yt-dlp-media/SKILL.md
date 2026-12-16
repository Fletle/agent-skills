---
name: yt-dlp-media
description: "Use when downloading video, audio or subtitles via yt-dlp."
version: 1.0.0
author: Agent
license: unspecified
metadata:
  hermes:
    tags: [video, audio, downloads, windows]
    related_skills: [ffmpeg-skill, motionmaxxing, business-motion-film, lemo-opuscar]
---
# Local download → edit → motion workflow

## When to Use

Use for requested URL downloads, source-media acquisition, existing subtitles and routing downloaded files into the installed editing or motion tools.

## Installation and scope

- `yt-dlp` is installed as an isolated uv tool with `[default]` extras (including EJS). Executable: `%USERPROFILE%/.local/bin/yt-dlp.exe`. User PATH includes this directory; existing shells can need reopening, so use the absolute executable if command lookup fails. Update with `uv tool upgrade yt-dlp`, not pip into the agent environment.
- Node 22 and FFmpeg/ffprobe are available. Include `--js-runtimes node` for YouTube's JS challenges; Node is not implicitly enabled by all yt-dlp releases.
- Download only the URL/scope requested, default `--no-playlist`, and preserve existing files with `--no-overwrites`. Quote URLs, choose a durable user-facing destination such as `%USERPROFILE%/Downloads/Video`, and use `--windows-filenames`. Avoid account/cookie extraction unless separately requested. Do not bypass DRM, paywalls or access controls; distinguish downloading from permission to republish.
- Probe the result through `ffmpeg-skill/scripts/probe.py` before planning edits. Successful installation does not guarantee every website or private video can be downloaded. Report extractor, network or auth failures honestly.

## Commands (bash or PowerShell, with the executable quoted appropriately)

Metadata only:
```
yt-dlp --ignore-config --no-playlist --js-runtimes node --simulate --print "%(title)s | %(duration)s sec | %(extractor)s" "URL"
```
Download up to 1080p, merge to MP4:
```
yt-dlp --no-playlist --no-overwrites --windows-filenames --js-runtimes node -f "bv*[height<=1080]+ba/b[height<=1080]" --merge-output-format mp4 -P "%USERPROFILE%/Downloads/Video" -o "%(title).160B [%(id)s].%(ext)s" "URL"
```
Audio only:
```
yt-dlp --no-playlist --no-overwrites --js-runtimes node -x --audio-format mp3 --audio-quality 0 -P "%USERPROFILE%/Downloads/Video" "URL"
```
List formats or subtitles first when selection matters: `yt-dlp --js-runtimes node -F "URL"`, `yt-dlp --js-runtimes node --list-subs "URL"`.
Existing/automatic subtitles without video:
```
yt-dlp --no-playlist --skip-download --write-subs --write-auto-subs --sub-langs "en.*" --convert-subs srt -P "%USERPROFILE%/Downloads/Video" "URL"
```
Sections: `--download-sections "*00:10-00:30"` needs FFmpeg; exact cuts can need `--force-keyframes-at-cuts` (re-encodes). Prefer download then `ffmpeg-skill` for controlled frame-exact edits. MP4 container alone does not ensure H.264 compatibility; request a codec export when the destination needs it.

## Choose the right installed skill

| Task | Skill / implementation |
|---|---|
| Download a reference, sound, existing subtitles | this skill / yt-dlp |
| Cut, resize, join, captions, loudness, delivery formats | `ffmpeg-skill` (complete local scripts under its skill directory) |
| Transcribe files locally | existing faster-whisper in `<LOCAL_VOICE_INPUT_ROOT>/.venv/Scripts/python.exe`; do not alter live dictation settings |
| Motion concept, temporal continuity, seek-safe HTML/GSAP render | `motionmaxxing` |
| Business ad, proof/CTA, independent review | `business-motion-film` |
| Named artistic style / code film | `lemo-opuscar`; library `<LEMO_OPUSCAR_DIR>`, core dependencies installed; optional voice/music tiers only on demand |
| User requests native EffectCraft or Resolve project | load its native application skill, keep editable layers/timeline; use motion principles without silently swapping renderers |

Finish with the actual files, verified media properties, and limits. Keep originals. Never claim creative-quality gates passed based only on an exit code. API-based image/voice/music generation is optional and requires explicit authorization; installation alone is not authorization to spend.
