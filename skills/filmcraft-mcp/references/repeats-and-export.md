# Repeats and reliable export

## Repeat an existing native edit
1. Read project_inspect and sequence_inspect immediately before mutation. Identify all picture/audio clips belonging to one cycle and record their track IDs, source bounds, effects and cycle length N in sequence frames. Preserve unrelated material.
2. Save a copy before editing. Interpret a request for five repetitions as five total cycles unless context clearly says five additional repeats.
3. Copy the original cycle, not successive copies: for k=1 through repeats-1, call command_run timeline.move with `{moves:[{clip:originalId,track:originalTrackId,time:{frame:k*N}},...],insert:false,linked:false,copy:true}`. Explicitly include every linked video/audio member once; disabling implicit link following avoids duplicating audio twice. This preserves native transforms and effects.
4. Re-read sequence_inspect. Sort clip intervals programmatically per relevant track and assert exact contiguous boundaries `[k*N,(k+1)*N)`, the expected number of clips, and total duration `N*repeats`. Ensure only the intended audio stream repeats.
5. Save As a separate version and verify the returned project path. Export the current sequence, retaining the editable native repeated timeline.

## Recover an uncertain export outcome
1. If the MCP reply is missing or interrupted, inspect `command_run jobs.list` and the exact output before another write. A file's existence or nonzero size does not prove a valid MP4: final container metadata may not have been written.
2. Wait for an active render rather than launching another. If it is explicitly cancelled/failed, use the saved native project for an independent FilmCraft export:
   ```text
   filmcraft-cli.exe --project PROJECT.fcproj export OUTPUT.mp4 --format h264 --range entire --quality 90
   ```
   Use absolute paths and a new output path if a pre-existing deliverable must be retained. Verify the saved project has the intended active sequence before headless export.
3. Require success with expected frames, empty offlineMedia and no unexplained warnings. Run ffprobe for dimensions, rate, frame count and stream duration, and `ffmpeg -v error -i OUTPUT.mp4 -f null -` for a full decode.
4. For repetition checks, decode reduced RGB frames and compare corresponding interior frames one cycle apart with a small lossy-codec tolerance. Also verify cycle boundaries from the native timeline; repeated sampled pixels alone cannot prove gap-free audio or every-frame equality.
5. Report picture duration separately from minor AAC-padding differences. Do not claim a perceptually seamless loop if the source ends in a flash and restarts on a dark frame; distinguish correct repeated playback from an invisible loop seam.
