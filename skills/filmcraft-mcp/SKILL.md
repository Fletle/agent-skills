---
name: filmcraft-mcp
description: "Use when connecting to FilmCraft MCP or its live editor."
version: 1.0.0
author: Agent
license: MIT
metadata:
  hermes:
    tags: [filmcraft, mcp, video]
    related_skills: [effectcraft-mcp]
---
# FilmCraft MCP

## When to Use
Connect to or automate the live FilmCraft video editor.

## Connection
- When the user asks to connect or shows a launch error, deliver a tested connection or a concrete blocker—not merely a transcription of the error. Perform the safe setup yourself when authorized; give manual launch instructions only when user interaction is actually required. Keep status reports short and result-first.
- Inspect actual processes, executable paths and listening ports before starting anything. Never kill an existing dirty editor to enable control.
- Read upstream `docs/agents.md` and `docs/control-protocol.md` in storytold/filmcraft for current contracts.
- Unlike EffectCraft, FilmCraft requires `FILMCRAFT_CONTROL_TOKEN`, 64 random hex characters, in BOTH the desktop and CLI bridge environment. Validate this prerequisite before issuing launch instructions. If a launch error rejects an otherwise valid port, check the full control-server prerequisites instead of assuming the port syntax is wrong; successful authenticated launch is the verification, not a guessed explanation of the error.
- Generate token with Python secrets.token_hex(32) into an inherited environment variable without printing it. Keep it out of arguments, logs, MCP configs and shared files. Launch desktop via subprocess.Popen with inherited env, without redirecting secrets to disk. Reuse that same terminal environment for later bridge calls; verify availability without printing its value. Never regenerate it while the existing desktop still uses the prior value.
- Installed all-users path observed: `C:/Program Files/ArtCraft/FilmCraft/filmcraft.exe --control 9876`. Discover actual install location instead of assuming it.
- Bridge: `filmcraft-cli.exe mcp --bridge 127.0.0.1:9876` (host:port, unlike EffectCraft's bare port). Initialize MCP newline JSON-RPC stdio and call `doc_inspect` or `project_inspect`. Check isError false and actual project identity before claiming connection. Parse large responses and print concise fields rather than dumping the entire timeline.
- Successful live smoke test was on FilmCraft 0.20.1; a new launch opened its Demo Project / Main Edit. Do not assume a new process contains the user's intended project; report exact identity and inspect before editing.
- Connection verification is read-only. It does not imply permanent registration as a first-class MCP tool. Use manage_connections for catalog servers; do not hand-edit mcp_servers configuration.

## Batch camera input LUTs
- If the live editor has no control listener, don't close it or overwrite the open project. Start from a fresh user-approved Save Copy if available. If only recovery/autosave is available, work in a separate output file, compare recovery to autosave and the live visible media/sequence, and clearly label the result as based on autosave, not the live project.
- Verify the vendor `.cube` matches the exact camera and log variant. FilmCraft's built-in DJI D-Log / D-Gamut is not DJI D-Log M. Inspect project/sequence and check media-to-video-clip coverage before applying; `lumetri.setInputLut` targets timeline clip IDs, not media item IDs. `lut.import {path}` returns `ref`; reuse that one `lib:` reference for each intended clip. Use `filmcraft-cli --project SOURCE --save-as OUTPUT run -` for a non-destructive headless batch, checking every reply. Reopen output with `inspect`, verify every clip's enabled Lumetri input LUT and unchanged audio, timing and source paths, then render a representative before/after frame. Ignore only the expected root project rename when comparing Save As copies.

## Native assembly and EffectCraft handoff
- Snapshot current live EffectCraft state via file.saveCopy before export; the user may have toggled layers since the previous render. Render that snapshot with EffectCraft CLI, then import the resulting video with FilmCraft media_import. This is a rendered-file handoff, not Dynamic Link or an editable embedded EffectCraft comp.
- Create a separate FilmCraft sequence via command_run file.newSequence {name,width,height,fps,video,audio}; media_import returns item IDs. timeline.place {item,track:'V1',audioTrack:'A1',frame:0,sourceIn:{frame:0},duration:{frame:50},video:true,audio:false,insert:false,matchSequence:false} inserts precisely 50 frames in the observed 24fps sequence. Set audio true on only one clip for comparisons to avoid doubling.
- For side-by-side complete 1920x1080 sources, a 1920x540 sequence plus native motion scale 50 and positions [480,270]/[1440,270] produces two full 960x540 panels without cropping or distortion. effects.setParam {clip,effect:'motion',param:'scale'|'position',value,keyframe:false}. Track names may be set with timeline.setTrack.
- command_batch uses {steps:[{id,params}],stop_on_error:true}; inspect completed/failed and every result. Save with file.saveAs, then verify project_inspect path and sequence_inspect clips, boundaries, transforms, single audio source.
- CLI render is headless-only; with --bridge use MCP render_frame {seconds,max_side}, whose image is in content, or render the saved project headlessly. Do not keep retrying CLI render --bridge.
- A native live export route is command_run file.exportMedia {path,format:'h264',width,height,fps,bitrateKbps,hardwareEncoding:'off',audio:true,sequence,range:'entire',wait:true}. Verify job completion and the actual file; a bridge disconnect can leave a cancelled job and an unfinalized MP4. Inspect jobs.list before retrying so an in-progress render is not duplicated. For saved projects, the native headless CLI export is a verified alternative. Check offlineMedia/warnings and frame count, then fully decode the export. AAC padding can make audio/container duration slightly longer than picture.
- For repeat assembly, frame-accurate verification and export recovery, follow [references/repeats-and-export.md](references/repeats-and-export.md).
