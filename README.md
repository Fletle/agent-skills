# Agent Skills Collection

A curated collection of practical, battle-tested AI agent skills (`SKILL.md`) covering deployment, local verification, media/video MCP automation, and Windows troubleshooting.

## Included Skills

| Skill | Description |
| --- | --- |
| [`cloudflare-workers-free-release`](skills/cloudflare-workers-free-release/SKILL.md) | Deploy, verify, and smoke-test Cloudflare Workers on the Free plan |
| [`local-web-project-run`](skills/local-web-project-run/SKILL.md) | Start, hash-verify, and inspect local web servers on Windows |
| [`davinci-resolve-mcp`](skills/davinci-resolve-mcp/SKILL.md) | Safe DaVinci Resolve & Fusion automation via MCP |
| [`effectcraft-mcp`](skills/effectcraft-mcp/SKILL.md) | Live EffectCraft automation and motion workflows via MCP |
| [`filmcraft-mcp`](skills/filmcraft-mcp/SKILL.md) | Live FilmCraft editor automation via MCP |
| [`yt-dlp-media`](skills/yt-dlp-media/SKILL.md) | Local video, audio, and subtitle acquisition via `yt-dlp` |
| [`windows-storage-cleanup`](skills/windows-storage-cleanup/SKILL.md) | Safe Windows disk-usage investigation and cache cleanup |
| [`local-voice-input`](skills/local-voice-input/SKILL.md) | Debugging runbook for local Windows Whisper voice dictation (PortAudio hotplug, Core Audio mute) |

## Usage

Copy any folder from `skills/<skill-name>` into your agent's skills directory (e.g., `~/.hermes/skills/`, `~/.gemini/config/skills/`, or `.agents/skills/`).

## License

[MIT](LICENSE)
