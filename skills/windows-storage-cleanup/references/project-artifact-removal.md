# Removing generated project artifacts on Windows

## Establish scope
1. Enumerate exact project outputs and directories. Maintain separate lists for generated files, generated directories, and protected original inputs. Include task-created scratch helpers and previews only when their provenance is known; do not erase shared tool caches or reusable skills.
2. Resolve ambiguities about original images/projects before deletion. Record hashes of protected originals so verification checks contents as well as existence.
3. For a canceled website or app build, close only its preview tab and stop only its dev server (use the recorded process session ID). Before recycling an entire checkout, inspect `git status --short --branch` and check that its current branch and changes belong to the discarded build. If it contains user work or provenance is unclear, keep the checkout and remove only confirmed generated outputs. Leave the supplied template, shared tools, and remote repository untouched.
4. Check whether native editors or media viewers still use the outputs. Do not silently discard unsaved edits or terminate applications.

## Recycle narrowly
A verified native PowerShell route for individual files is:
```powershell
Add-Type -AssemblyName Microsoft.VisualBasic
[Microsoft.VisualBasic.FileIO.FileSystem]::DeleteFile(
  'C:\absolute\generated-file.mp4',
  [Microsoft.VisualBasic.FileIO.UIOption]::OnlyErrorDialogs,
  [Microsoft.VisualBasic.FileIO.RecycleOption]::SendToRecycleBin
)
```
Generate literal arguments from an explicit approved manifest, escaping apostrophes. Read back each target's existence after the operation; batch success is not assumed.

For an approved generated directory, if whole-directory recycling is unavailable, enumerate its files without traversing symlink/reparse boundaries, recycle those files individually with the same route, then remove only verified-empty subdirectories deepest-first using `Path.rmdir()`. This preserves recoverable file contents while removing empty containers. Do not silently replace recycling with permanent recursive deletion.

Handle failures per target so one locked video does not prevent removal of independent authorized scratch files. Recompute the remaining paths before retrying; do not replay already-completed operations.

## Identify a lock owner
Use Windows Restart Manager read-only APIs through ctypes or an existing local diagnostic:
1. `RmStartSession` creates a diagnostic session.
2. `RmRegisterResources` registers the exact remaining file path.
3. `RmGetList` first obtains the required process-list count, then fills `RM_PROCESS_INFO` records. Read the PID and application name.
4. Always call `RmEndSession`.

A media file may be held by a chat client's embedded player even when no standalone video-player window is visible. Report the actual owner and ask the user to close that file's preview. Do not call Restart Manager shutdown functions or kill the owner as part of routine cleanup.

## Verify and report
- Assert all unlocked approved targets disappeared and every protected original still exists with the same hash. For an owned preview server, also confirm its loopback listener is no longer reachable; closing the preview tab alone does not stop it.
- State any residual file and verified lock owner plainly. Do not claim completion until that file is removed.
- Recycling is recoverable removal from the workspace, not immediate disk-space reclamation; do not empty the Recycle Bin without separate authorization.
