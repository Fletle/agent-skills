---
name: davinci-resolve-mcp
description: "Use for safe DaVinci Resolve/Fusion MCP work."
version: 1.0.0
metadata:
  hermes:
    tags: [davinci-resolve, fusion, mcp, compositing, diagnostics]
    category: creative
---

# DaVinci Resolve MCP

Use the DaVinci Resolve MCP tools to inspect projects, timelines, Fusion compositions, node graphs, parameters, and connections. Prefer API inspection over guessing from node names or changing controls blindly.

## Core workflow

1. Call `get_resolve_status` and confirm Resolve is running and reachable.
2. Use a read-only `run_script` probe to identify the current project, timeline, active Fusion composition, and current frame.
3. Before relying on an unfamiliar API member, query `search_scripting_api`; request specific types with `get_scripting_api` only when needed.
4. Enumerate the composition with `comp.GetToolList(False)`. For every tool, record at least `TOOLS_Name` and `TOOLS_RegID` from `GetAttrs()`.
5. Reconstruct connections by iterating `tool.GetInputList()`, calling `GetConnectedOutput()`, then `GetTool()` on the connected output.
6. For suspected nodes, read controls at `comp.CurrentTime` with `tool.GetInput(input_id, time)`. Obtain stable IDs and labels from `input.ID` and `input.Name` rather than trusting numeric dictionary keys.
7. Narrow the diagnosis to the smallest plausible node/control and explain the evidence.
8. Mutate only when the user explicitly authorizes it. Wrap approved edits in a named undo event and verify the resulting value/output.

## Control-surface preference and audio API limits

- For this user, prefer Resolve MCP and inspect its API before desktop automation. The user explicitly permits Computer Use as a fallback when the required control is unavailable through MCP; do not treat MCP-first as MCP-only. Continue independent work without asking; stop only for a genuine blocker or required user decision.
- The observed Resolve 21.1 API exposes clip/track `GetVoiceIsolationState` and `SetVoiceIsolationState` with `{isEnabled: bool, amount: int}` but no Dialogue Separator controls. `resolve.GetFairlightPresets()` can discover existing presets; do not apply a broad timeline preset blindly. Clearly distinguish Voice Isolation from Dialogue Separator, disclose any alternative before applying, constrain it to the intended speech clip/track, and read back exact values. No GUI or auditory verification means no claim that room echo was actually removed.

## Read-only first

When the user asks to investigate, recommend, or “don’t change anything”:

- Do not set inputs, add/delete nodes, reconnect edges, move the playhead, or save the project.
- Reading `GetAttrs`, `GetInputList`, `GetInput`, `GetToolList`, and graph connections is safe.
- Report explicitly that nothing was changed.
- Preserve a compact before-state for any proposed control: node, input ID/label, current value, current frame, and nearby graph path.
- Give one reversible test first, including the exact old value and how to undo it. Do not dump a dozen speculative toggles on the user.

## Fusion image-boundary diagnostics

For visible rectangular cutoffs around glow, blur, rays, masks, or transformed transparent elements:

1. Trace the affected visual branch all the way to `MediaOut`, not merely every node whose name sounds relevant.
2. Inspect controls named `ClippingMode`, `Edges`, `FitMask`, `UseFrameFormatSettings`/`Auto Resolution`, `Width`, and `Height` on that branch.
3. Distinguish frame boundary, image Domain of Definition (DoD), mask boundary, and transformed canvas edge. They can look alike but require different fixes.
4. A `Clipping Mode = Frame` value on a blur/matte operation is a strong *candidate*, not proof. Recommend a temporary `Frame → None` test only when that node lies on the affected branch.
5. Avoid changing matte-generation nodes first; `MatteControl`, `ErodeDilate`, and mask nodes may alter the silhouette or alpha. Prefer the latest downstream light/blur node that can explain the cutoff.
6. Edge modes such as wrap/mirror/duplicate can create repeated imagery. Do not recommend them casually for isolated stars, logos, or transparent subjects.
7. If the first test does not remove the boundary, restore the original value before testing the next hypothesis.

See `references/fusion-node-graph-diagnostics.md` for probe patterns and interpretation notes.

## Approved mutation discipline

When authorization is explicit:

1. Capture the exact before-state.
2. Use `comp.StartUndo("descriptive change")`.
3. Set only the agreed input.
4. Finish with `comp.EndUndo(True)`.
5. Read the input back and verify the output where possible.
6. On failure, restore the old value or use the undo event; do not leave a half-modified graph.

For broader edits, first duplicate the Fusion composition/version when the API and project structure allow it, then work on the duplicate.

## Choosing a model for Resolve MCP work

When the user asks which GPT model to use, treat the model catalog as fast-moving current information rather than answering from remembered rankings:

1. Read the exact model names currently offered in the user's picker when they provide them; preserve version suffixes such as `6`, `6.1`, and `Sol` rather than collapsing them into a family name.
2. Check current first-party model documentation or release notes before ranking the options. Compare the properties that matter here: multi-step tool use, agentic reliability, coding/scripting, instruction adherence, factuality, latency, and cost.
3. Give the recommendation first and keep it concrete: one default model plus the reasoning-effort setting. Add alternatives only when they serve a clear cost/speed trade-off.
4. Prefer the newest improved point release in the same tier when first-party documentation says it improves tool use, factuality, or intent adherence at comparable cost. Do not recommend an older release merely because it was previously considered flagship.
5. For this user, use `high` reasoning as the normal setting for Resolve MCP work; reserve `xhigh`/`max` for tangled Fusion graphs, difficult diagnostics, or large automation jobs.

Pitfall: Never infer the available model list from the model running the current chat—the picker may already expose newer versions, and a confident stale recommendation is worse than a short verified lookup.

## Media-analysis prerequisites

- Confirm that a working vision tool can actually inspect extracted frames before promising to match a video reference. Passing local image paths to a delegated agent does not guarantee visual access; if it reports no vision, do not describe the reference as inspected.
- `MediaPoolItem.TranscribeAudio()` can exceed the MCP script timeout. After a timeout read `GetTranscription()`; do not assume completion or repeatedly launch transcription.
- Local Faster Whisper can fail with `mkl_malloc: failed to allocate memory` when RAM is exhausted. Check live free physical memory and heavy processes before retrying; do not terminate user applications without permission.
- Use ASCII names for timelines created through this MCP bridge if Unicode names read back as mojibake, and verify the exact created name and clip list.
- Read back actual `GetStart`, `GetEnd`, `GetDuration`, and `GetSourceStartTime` after `AppendToTimeline`; source/timeline FPS conversion and end-frame semantics can leave 1–2-frame gaps. Append sequentially using each actual `GetEnd` and generate external audio from actual clip timing, not predicted offsets.
- Fusion caption expressions can carry Russian UTF-8 safely as ASCII Lua decimal byte escapes (`\\208\\...`); verify `GetInput('StyledText', sample_frame)` returns the intended Cyrillic. Fusion time on source clips may use source FPS, not timeline FPS.
- Apply Fusion in small batches with checkpoints; large batches can hang Resolve and the MCP server. If status calls time out and the OS reports `Responding=false`, do not keep issuing writes or force-kill the user's unsaved editor. Separate exported drafts from unverified native-project completion.
- For iPhone HLG sources rendered outside Resolve, use an explicit HLG-to-Rec.709 tone-map and preserve rotation. Validate final video decoding, matching audio/video durations, and measured loudness. Avoid describing that technical verification as visual or auditory review.

## Rough-cut assembly and render checks

- Export the current project before assembly, retain original MOV files, and create separate ASCII-named timelines for unrelated topics. Read actual source FPS from `GetClipProperty('FPS')`; iPhone variable-frame-rate files can report a different nominal FPS in FFprobe than Resolve uses for source-frame indexing.
- Cross-check semantic speech selections with word timestamps and signal-level pause detection. ASR can spread a one-syllable word across seconds of silence; never use that word duration as evidence of continuous speech. Preserve breathing room rather than removing every silent interval.
- After assembly, verify every video/audio pair's start, end, source time and links, as well as zero unintended gaps. Re-transcribe rendered dialogue to check retained structure; explicitly distinguish this from a full visual/aural review.
- Use `Project.SetCurrentRenderMode(1)` for a single-file export; `SetRenderMode` is not an API member. Validate render-setting return values individually when a batch fails: NVIDIA H.264 can reject `VideoQuality` even when other settings work. Do not block export on an optional quality field; measure the actual encoded output afterward.
- For managed SDR export, enable separate color space/gamma before setting them. A combined `colorSpaceOutput='Rec.709 Gamma 2.4'` can fail; `colorSpaceOutput='Rec.709'` plus `colorSpaceOutputGamma='Gamma 2.4'` is accepted. Read back all color settings and avoid leaving a failed gamut change paired with an unrelated gamma. A verified working configuration is managed-v2 Custom, separate space/gamma, Rec.2020/Gamma 2.4 timeline, Rec.709/Gamma 2.4 output, DaVinci input/output DRT; verify each source's HLG input tag.
- Check managed-color settings on each custom timeline, not only the project. Custom timelines can retain a snapshot of the old unmanaged color settings after successful project-level changes; apply and read back `Timeline.SetSettings` before rendering.
- Animated transparent graphic cards can be rendered locally as ProRes 4444 (`prores_ks`, profile 4, yuva444p10le, alpha_bits 16), imported on V2, and appended at explicit record frames using full media extents. Verify Straight alpha, actual duration and native-rendered accent/text pixels. Clearly distinguish raster/video cards from editable native Text+.
- After FFmpeg loudness processing, validate sample count and waveform correlation, not only container duration. Filters can emit WAVs shorter than the requested trim despite apad/atrim. Reset timestamps, compensate limiter latency, output PCM samples, pad/truncate to the exact timeline sample count, and check beginning/middle/end correlation before importing on a separate dialogue track.
- When visual access is unavailable, local face detection can support conservative card placement, but report it as sampled algorithmic geometry, not a visual review. OpenCV 5 may omit CascadeClassifier; a verified local fallback is opencv-python-headless 4.12.0.88 in an isolated design venv.
- Confirm Resolve render jobs report Complete, fully decode MP4 outputs, check dimensions/FPS/audio duration and loudness, and export DRP/DRT backups. A preserved quiet original dialogue track is a rough-cut limitation, not a final mix.

## Music-pack assembly pitfalls

- Discover both user-selected music and SFX directories, and inspect their usage notes. A folder labelled no-copyright does not establish a license for commercial-library or soundtrack files; report rights as unverified unless actual license evidence exists.
- For imported audio-only WAVs, source-frame indexing can follow the project FPS (e.g. 24) even on a 30 fps custom timeline. Avoid supplying timeline frame indices as source start/end. Full-duration stems with silence outside the cue can be appended using only mediaPoolItem/mediaType/trackIndex/recordFrame; verify actual end and source time. Read the native audio gain property as `AudioVolume`, not `Volume`.
- Put overlapping risers and impacts on separate tracks. AppendToTimeline on the same track can trim an incoming impact to the previous riser's rounded end and shift source time, losing its transient. Verify start/end/source time after inserting all effects.
- Set a timeline current before reading GetIsTrackEnabled; querying a noncurrent timeline may return false even though its rendered audio is enabled. Validate exports against prepared PCM with correlation, gain, and beginning/middle/end lag checks; distinguish these measurements from creative listening review.
- Keep processed music as separate stems and effects as separate clips, with source-offset manifests and cue markers. State honestly when ducking/fades are baked into WAV rather than editable Fairlight automation.
- A user-preferred music item with an empty file path may be a Compound, not missing media. Preserve its internal edit: render that track solo to PCM on a duplicated timeline, transfer the established gain/duck envelope to that rendered edit, retain the original compound disabled, and verify no duplicate music is enabled. Preserve a shorter music endpoint with its own fade rather than stretching or looping without permission; disclose any silent picture tail.
- When a user names CURRENT A3 as the authoritative music edit, freshly capture that live track and keep the processed result on A3 with A2 disabled. Do not move the result to A2, substitute an earlier capture, restore an older A3, or toggle unrelated tracks permanently. Keep the current compound in the media pool and a pre-change DRP/DRT backup. If API-only processing requires a rendered WAV, say the ducking is baked and distinguish preserved musical edits from native compound editability; do not claim the original timeline item was untouched after replacement.
- Track enable/disable writes can return false on the Deliver page. Open Edit, allow the timeline to load, then set and read back track states before a solo render. Restore intended states afterward. For WAV-only render, set `ExportVideo=False`, `ExportAudio=True`, `AudioFormat='wav'`, `AudioCodec='lpcm'`; `SetCurrentRenderFormatAndCodec('wav','lpcm')` can fail because that method selects video containers. Verify the queued job reports Wave, audio only and the exact range.

## Travel montage and visual review

- For this user's travel edits, prioritize people, actions, reactions, and genuine laughter; keep solo walking brief and avoid long runs of empty underwater rocks. A technically sharp shot is not automatically interesting. Replace rejected filler with complete human actions (preparation → action → reaction), not another category of repetitive filler.
- Do not use ASR text alone to select humorous moments: laughter often disappears from transcripts. Cross-check dense visual reactions with audio-event detection and include the setup plus the laugh. When a specific incident is ambiguous, ask for a quoted phrase or source time rather than claiming a guessed collision is verified. No-VAD short-window ASR may recover a user-provided speech anchor missed by VAD, but wind/noise also induces hallucinations; retain uncertainty.
- Preserve user-added adjustment clips and LUT paths by duplicating the live timeline, recording adjustment identity/node LUTs, and reading them back after changes. Re-read timeline state immediately before mutation: the user may append a full source at the far right while identifying an episode. Keep that reference and all unrelated edits; explicitly constrain render MarkIn/MarkOut and verify the queued job range so the reference is not accidentally exported.
- For low-memory local laughter candidate detection, see `references/audio-event-selection.md`; classifier scores are candidate evidence, not a listening review or proof of a physical boat impact.
- Restore user-marked source audio from the LIVE picture selection, not an earlier edit manifest: the user may have slipped a 59.94 fps shot. Match native audio/video `GetSourceStartTime()` exactly as well as timeline boundaries; `GetLeftOffset()` can be expressed in timeline frames and is not interchangeable with source-frame indexing. Keep restored originals on a separate editable track, link each picture/audio pair, and duck music only around the requested intervals.
- Do not assume failed clip coloring was cleared by the user: check `SetClipColor`'s return and read back. `Cyan` is a marker color, not an accepted clip color in the observed Resolve build; use an API-supported clip color such as `Teal` or leave new clips uncolored. Identify your temporary/new items by stored IDs, not an assumed successful color assignment.
- `GetCurrentVideoItem()` can return the top Adjustment Clip rather than the underlying picture. For frame checks, find the V1 item whose actual start/end contains the playhead. After changing time/transform, allow viewer refresh and read back timecode before exporting stills.
- If an original MOV/MP4 has a bad display matrix, inspect both autorotated and `-noautorotate` source frames; do not reject otherwise useful footage solely from a rotated proxy. If per-item rotation crops incorrectly, create only the needed short derived media with `-display_rotation 0 -noautorotate`, original pixel orientation, 10-bit ProRes and no color filters. Verify zero rotation metadata, expected frame count, pixel correlation against the unrotated source, and native output. Preserve the original file unchanged and include the derived asset path in the project handoff.

- Check both timeline-item colors and media-pool colors: user-selected orange clips can have `TimelineItem.GetClipColor() == 'Orange'` while the pool item is uncolored. Preserve selected live audio independently of picture cutaways.
- For DJI folders, `.LRF` files are usable low-resolution video proxies for local contact sheets; keep original MP4s as native timeline sources. Review three samples across each proposed selection, not just a single attractive frame: fingers, clothing, and blur can enter seconds later. Review actual rendered frames separately.
- For 'brightest cave moments', rank sustained visible area and midtone brightness, then semantically reject bright underwater/obstructed frames and direct flashlight glare. Raw/proxy brightness is not final readability: an existing user LUT can crush shadows. Before a full render, use native `ExportCurrentFrameAsStill` at several points in the exact selected intervals with the current adjustment active. Select lit walls and readable silhouettes rather than falsely describing black detail; never add exposure/color changes without permission.
- For mixed source/timeline FPS, probe the exact source in/out on an isolated temporary clip outside the film range and delete it in `finally`, verifying original clip IDs afterward. Fractional endpoint rounding can jump from one frame short to one frame long; bracket and test the midpoint rather than oscillating by a whole source/timeline ratio. Verify actual start/end/duration before inserting into a tight existing slot, so an overlong clip cannot trim an unmarked neighbour.
- Do not conclude that attached paths give delegated agents visual access. If native vision is absent, an existing configured auxiliary route can analyze actual image bytes. Standalone scripts importing Hermes internals must import `hermes_bootstrap` before dependency-heavy helpers; bootstrap may relaunch and does not preserve the script directory on `sys.path`, so set needed absolute import directories explicitly. Load only the active profile's `.env` via dotenv without printing secrets. If the configured vision provider is unauthorized, report it; a per-call `async_call_llm(task='vision', provider=..., model=..., messages=...)` can use an already-authorized supported backend without editing profile config. Warn before escalating to a stronger paid model.
- Confirm `AppendToTimeline` endpoint semantics with one real clip. Resolve 21.1 has returned one frame short for `endFrame=start+duration-1`, and exact duration for `endFrame=start+duration`; always inspect actual GetStart/GetEnd/GetSourceStartFrame rather than assuming inclusive ends.
- `SetFades({'FadeIn': frames, 'FadeOut': frames})` supports native video and audio fades in Resolve 21.1. Use `SetProperties` for item properties on current API.
- When building music ducking externally, keep exact timeline sample count, import the stem on the intended music track, and retain the original music on a clearly named disabled reference track. Label baked gain envelopes honestly; keep dialogue as linked native source clips with editable gain/fades. Validate rendered dialogue by subtracting the prepared music and correlating with gain-adjusted source audio, away from fades.
- Render-setting batches can fail because `SelectAllFrames=False`, `ReplaceExistingFilesInPlace=False`, or `VideoQuality` is rejected. Set fields individually, verify required output/range fields in `GetRenderJobList`, and use timeline MarkIn/Out. Do not silently accept a partially applied render configuration.
- Preserve source framing intentionally: project `scaleToFit` on 4:3 action-camera footage in a 16:9 timeline produces pillarboxes. Do not call that full-bleed; offer reframing only with headroom review, rather than silently cropping people.

## Retake-removal editing

- For this user, a restarted spoken phrase means the earlier attempt is rejected: retain the last complete take, remove linked picture and dialogue together. A whole-clip-only pass is NOT completion: inspect inside every long clip for retried phrases and words. Preserve fresh manual edits by re-snapshotting live V1/A1 before a second pass. Distinguish intentional emphatic repetitions and unique explanatory content from retries; do not delete an entire long clip just to remove a repeated tail.
- For API-only phrase splitting, retain a duplicate reference timeline and pre-change DRP. For each affected V1/A1 pair, capture source start frames, per-source FPS, all GetProperty values, audio channel mapping and grades. Delete only that pair without ripple, append source-frame subsegments at the original record frames, copy properties/grades/mapping, link each pair, verify actual durations, then ripple-delete only the rejected subsegments with unrelated tracks locked. Batch and checkpoint; verify no gaps, exact retained picture source frames, linked audio boundaries, manual edits and foreign track positions. At 30fps source /25fps timeline, endFrame=startFrame+duration*30/25 returned exact durations; still validate every piece.
- Identical ASR source word intervals can span two silence-cut clips and appear twice in a mapped transcript without two spoken occurrences. Treat these as ambiguous, not automatic duplicate cuts. Zero-duration ASR tokens are point annotations, not valid phoneme-safe boundaries; flag them explicitly rather than deleting text or pretending alignment is reliable. Native structural checks and text review are not a full listening review.
- Obtain native MediaPoolItem transcripts and map their word timecodes using each source's FPS, not timeline FPS. Silence-tightened timeline source offsets must be mapped per item. Preserve pre-edit DRP and a manifest.
- GetItemListInTrack('audio',i) can include transition items such as Cross Fade 0 dB with no MediaPoolItem. Filter actual media clips before pairing V1/A1 by boundaries and source. RippleDelete may regenerate surviving item IDs and adjust transition handles; verify retained sources/timing, links, and contiguous boundaries rather than assuming all IDs persist.
- When edits are limited to V1/A1, temporarily lock unrelated tracks with Timeline.SetTrackLock, restore original lock states in finally, and read back unrelated track IDs/start/end unchanged. Report the scope honestly if only unambiguous whole-clip retries were removed; native structural checks do not establish full listening review.

## Pitfalls

- `GetToolList()` includes modifiers such as `BezierSpline`; do not count every returned operator as a visible image-processing node.
- The dictionary key from `GetInputList()` may be numeric or opaque. Use `input.ID` and `input.Name` for meaningful controls.
- Node names alone do not establish which branch produces the artifact. Verify connections.
- `SaveSettings()` may not yield a useful serializable table in every Resolve context. Direct input enumeration is usually more reliable for diagnostics.
- Do not present an untested candidate as a confirmed fix. State confidence and the observation that would confirm or reject it.
- Use `run_script_unsafe` only when actual OS/filesystem access is necessary; ordinary graph inspection belongs in sandboxed `run_script`.
