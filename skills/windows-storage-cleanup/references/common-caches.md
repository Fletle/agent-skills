# Common Windows storage targets

## Microsoft Store package data

`%LOCALAPPDATA%/Packages` holds per-package settings, databases, caches, and state. The root is not a cleanup target. Rank package children first, then inspect `LocalCache` versus `LocalState`:

- `LocalCache` is often regenerable, but may mix browser/WebView site data and sessions.
- `LocalState` commonly holds durable application data and must be treated as state until proven otherwise.
- Prefer **Settings → Apps → Installed apps → Advanced options → Repair/Reset** when the data boundary is unclear; warn that Reset can sign the user out or erase local app state.

## WSL and Ubuntu `ext4.vhdx`

An `ext4.vhdx` under a distribution package's `LocalState` is the Linux filesystem, not temporary cache.

Decision path:

1. Measure the distribution directory and identify the VHDX.
2. Check registered distributions and whether the corresponding package remains installed.
3. If active, use the supported export/unregister/uninstall workflow; do not manually delete its VHDX.
4. If neither registered nor installed, explain that the directory is likely orphaned but may still contain recoverable Linux files. Delete only after the user explicitly confirms those files are not needed.
5. After deletion, verify the exact package-family directory is absent and report the measured space reclaimed.

## Browser and Teams package caches

Chromium/WebView package trees can include cache, Service Workers, IndexedDB, extension state, history, and profile databases in nearby directories. Prefer in-app **Clear browsing data** for browser cache and Windows **Repair/Reset** for Teams. Do not erase the whole package directory merely because most measured bytes sit under `LocalCache`; local sessions and site data may be collateral damage.

## NVIDIA `DXCache`

`%LOCALAPPDATA%/NVIDIA/DXCache` contains regenerable DirectX shader cache. It is safe to clear its contents after closing games, browsers, editors, renderers, and other GPU-accelerated applications. Keep the directory itself. Warn that first launches may be slower or briefly stutter while shaders recompile. If the cache is unexpectedly huge, measure individual files before cleanup rather than assuming the displayed Explorer size is accurate.