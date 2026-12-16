---
name: windows-storage-cleanup
description: Use when cleaning or investigating Windows disk usage.
version: 1.0.0
platforms: [windows]
metadata:
  hermes:
    tags: [windows, storage, disk-cleanup, cache, appdata, wsl, nvidia]
    related_skills: [windows-security-triage, windows-shell-troubleshooting]
---

# Windows storage cleanup

## When to Use

Use this workflow when a Windows folder is unexpectedly large, the user asks whether an AppData directory is important, or the user wants a safe cleanup with measured reclaimed space. Do not use it as malware triage or as permission to bulk-delete application data.

## Procedure

1. **Measure the exact target before recommending deletion.** Use `du -sh 'C:/path'` for total allocated size, then rank direct children and files:
   ```bash
   du -sh 'C:/path'/* 2>/dev/null | sort -hr | sed -n '1,20p'
   find 'C:/path' -type f -printf '%s\t%p\n' 2>/dev/null | sort -nr | sed -n '1,20p'
   ```
   Report the measured total and the few entries responsible for it; do not infer size from folder names.

2. **Classify before acting.** Separate disposable caches from profiles, databases, virtual disks, cloud sync data, and application state. Never recommend deleting a broad container such as `AppData/Local/Packages`; inspect the package-specific child and its `LocalCache`/`LocalState` role instead.

3. **Check application ownership and live state.** Close the owning program before deleting cache files. For package or subsystem data, verify whether the app/subsystem is installed before treating a directory as orphaned. A stale-looking directory can still contain the only copy of user data.

4. **Choose the least destructive cleanup path.** Prefer the application's own cache-clear/reset/uninstall path when profile or state data is mixed in. Directly delete only a narrowly identified disposable cache, or an explicitly approved orphan whose data-loss consequence has been stated.

5. **Preserve the container when appropriate.** For regenerable caches, delete contents rather than the parent directory unless the application is uninstalled or the entire package directory is confirmed orphaned.

6. **State the immediate side effects.** Mention logout/reset risk for application data, loss of subsystem files for virtual disks, and temporary shader compilation or slower first launch after clearing graphics caches.

7. **Verify after mutation.** Check that the exact target no longer exists or that its contents are gone, and report reclaimed space from the pre-delete measurement. Never claim cleanup from command success alone.

## Project-artifact cleanup

- Inventory exact generated outputs, backups, asset directories and task scratch files before deleting. Separate user-supplied references from agent-created derivatives; when 'everything except the video' leaves originals ambiguous, ask one scoped question rather than deleting inputs by association. For this user, preserve their original media and original project when they choose generated-files-only cleanup.
- Prefer the Recycle Bin for user-facing project files. Record the protected originals and compare their hashes before/after; use an explicit deletion manifest, not broad filename-pattern deletion.
- If deletion partially succeeds, recompute the remaining manifest and continue only on independent unlocked targets. Diagnose a sharing violation before retrying; identify the lock owner rather than guessing from visible app windows. Do not terminate an unrelated app or close unsaved work to force deletion.
- Report any locked residual by exact filename and owner, and request only the required release action. Never describe partial cleanup as complete or emptied-Recycle-Bin space as reclaimed when files were only recycled.
- See [references/project-artifact-removal.md](references/project-artifact-removal.md) for recyclable deletion and lock-owner discovery.

## Safety gates

- Treat recursive deletion as destructive: require clear user authorization for the exact scope, then use a quoted literal path and verify it afterward.
- Never delete an entire shared Windows application-data root to solve one oversized child.
- Do not call a virtual disk “cache.” Deleting it destroys the filesystem it contains.

## Reference

See [references/common-caches.md](references/common-caches.md) for package, WSL, browser, Teams, and NVIDIA cache-specific decisions.