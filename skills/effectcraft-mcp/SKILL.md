---
name: effectcraft-mcp
description: "Use when driving EffectCraft via MCP or rebuilding motion."
---
# EffectCraft live automation

- Discover the live executable command line and listening loopback port before connecting. The desktop must run with `--control PORT` (or its documented environment variable). Never close/restart a dirty project without consent.
- Windows all-users executable location can be `C:/Program Files/ArtCraft/EffectCraft/`; inspect the actual process instead of assuming PATH.
- Use `effectcraft-cli.exe mcp --bridge PORT`: newline-delimited JSON-RPC stdio. Initialize with protocolVersion `2024-11-05`, empty capabilities and clientInfo; send notifications/initialized, then tools/call. Read `isError` and inner script `ok`, not just exit code.
- Inspect `get_state`, `get_project`, `get_comp`, `describe_command` before edits. Save live state via `execute_command` -> `file.saveCopy {path}` before modifying, rather than relying on an older disk copy.
- `run_script {code,name}` supports AE-style `app.project.activeItem`, layers.addShape/addSolid/addNull/add, ImportOptions(new File(path)), native Shape vertices, and transform properties. Use native shape geometry/keyframes/expressions for editable motion, not a single imported reference video.
- Shape setup: Root Vectors Group -> Vector Group -> Vectors Group -> Vector Shape - Group and Vector Graphic - Fill. Transform paths use `ADBE Position`, `ADBE Scale`, `ADBE Rotate Z`, `ADBE Opacity`.
- Remove all keys (`while(p.numKeys>0)p.removeKey(1)`) before `setValue`: setting a keyed property directly throws. A failed script may leave partial edits; inspect exact state and clean up only known newly-created objects before retrying.
- Use parent null screen-space nonuniform scale for perspective squash after a child's rotation. Squashing a cursor's local X before rotation can unnaturally thin its fingers.
- Save As to a new project path to preserve the user's original. Keep imported asset files in a durable adjacent directory, not scratch. Verify live comp state after saving.
- `render-frame --bridge PORT --time SECONDS --out PATH --json` renders the live composition. `render --bridge` is refused; render the saved project headlessly with `render --project PATH --gpu --out PATH --format h264 --audio on --json`, or discover native renderQueue commands for a live render.
- Validate final dimensions/FPS/frame count/audio streams with ffprobe and decode the entire export with ffmpeg. Inspect rendered sample pixels through working vision; a contact sheet's unused black cells are not proof of black frames. Distinguish sampled review from frame-by-frame fidelity.

## Reference analysis

Extract a dense contact sheet before reconstructing motion; 2 fps misses fast transitions. Confirm a vision route actually sees pixels. Delegating local image paths does not guarantee child vision. If the configured auxiliary vision route fails auth, do not invent a description. On this host the already-authorized `async_call_llm(task='vision', provider='openai-codex', model='gpt-6.1-sol', messages=[...image_url data URL...])` worked after importing hermes_bootstrap; inspect only response content and do not print credentials. Warn before switching to a stronger paid model.

## Editable globe motion

- Use Natural Earth country GeoJSON to build native shape layers in a 2048×1024 equirectangular precomp. For centered shape coordinates: `x=lon*2048/360`, `y=-lat*1024/180`; each polygon is a path/fill/stroke group. Apply native `Sphere Wrap` (`ec.perspective.ccsphere`) to the precomp layer. Discover effect parameter IDs with `list_effects`, then set `effects/#1/rotationY` and `radius`. Positive Y rotation brings western longitudes forward; `72*time` makes a full five-second revolution. Country-fill color expressions remain editable and follow the wrap.
- New text defaults to centered justification in this build. Before positioning at a left inset, set anchor X to `layer.sourceRectAtTime(0,false).left`; preserve anchor Y=0 for baseline positioning. Otherwise long labels clip off the left edge despite apparently valid Position values. Recompute after changing text/size.
- Constrain maximum apparent globe radius to the header/footer content band, including atmospheric rings, not just comp bounds. Review the largest-zoom frame and the longest country label before export.

## Compatibility

Do not trust stale README/parity headlines about AE import. Installed 0.24.1 exposed `file.importAep`, `file.exportAep`, and WASM plug-in install commands. Discover actual installed commands. Native AE `.aex` is a different ABI from WASM and OFX; glumbis/effectcraft openfx is an experimental community fork, not automatic support for AE plug-ins.
