---
name: local-web-project-run
description: Start and verify a local web project the user asked to run.
version: 1.0.0
author: Agent
license: MIT
metadata:
  hermes:
    tags: [local-dev, windows, servers, browser, verification]
    related_skills: [windows-storage-cleanup]
---

# Running a local web project

## When to Use

- The user points at a project directory and says "run it / запусти локально", "start the server", "запусти" and expects a page in a browser.
- You need to tell the user which local/LAN URL to open, or why the port is busy.
- Use the tabletop workflow below when evaluating or adapting a third-party game for the multiplayer web app, even before a local preview exists.
- Not for deploying to a host — that is a different task.

The deliverable is a verified page in front of the user plus the URLs they need, not a status report. Exit only after the served bytes and the open window are both confirmed.

## Procedure

1. **Read the project's entry points first**: `package.json` scripts, README, `Start *.cmd`. That tells you the port, the start command and whether installs are needed. Check declared dependencies locally before installing anything. For a copied prototype, check that every advertised script has its entry file and resolves its dependencies without a sibling checkout. A design-only export is a visual reference, not a working server. When combining it with a game, use the user-selected playable version and keep local preview separate from production.

2. **Check the port BEFORE starting.**
   ```bash
   netstat -ano | grep ':3210' | head -5
   ```
   If something is already listening, a `curl -s -o /dev/null -w '%{http_code}' http://localhost:PORT/` returning 200 does **not** mean it is the right app — any local server can answer on that port.

3. **Prove the listener is this project** by comparing bytes, not by trusting the title:
   ```bash
   curl -s http://localhost:PORT/ | sha256sum
   sha256sum public/index.html   # or the served root file
   ```
   Compare the actual route mapping and changed JS/CSS assets too: matching HTML alone can hide a stale server-side asset snapshot. Repeat the comparison after each edit if the server preloads assets (e.g. `readFileSync` into a startup `Map`): a browser reload cannot refresh those bytes. On mismatch, start the updated checkout on a fresh port without interrupting an active room, confirm the changed assets there, and rerun affected browser checks against that explicit URL. Discard both passes and failures from stale listeners.
   `Get-CimInstance Win32_Process -Filter 'ProcessId=N'` shows the command line, but cwd is unknown there — a bare `node server.mjs` cannot prove which project it serves. The hash check can.

4. **Start it as a managed background process** with a readiness pattern, not fire-and-forget:
   ```bash
   cd "<PROJECTS_DIR>/<name>" && npm start
   ```
   `terminal(background=true, notify=["listening", "http://"])`. Then poll `process_manage(action='log')` — do not assume the launch worked. `EADDRINUSE` in the log means step 2 was skipped.

5. **Verify the deliverable before opening it.** For a changed app with a declared build, run `npm run build` and `npm test` from the target checkout, preserving each exit status. Inspect the build output before selecting the listener. For a Node bundle, run its generated server on loopback; for a static asset directory paired with a Worker, use the project's local Worker command or integration harness. Exercise the built routes, not just the source server: a static directory has no Node entry point and cannot validate API routing. For a multi-game site, check the chooser, every game entry, legacy invitation URLs and a create/join round trip. A Node bundle must include the server's transitive runtime modules and public assets at their expected relative paths; a working Node build does not verify a Worker deployment.

6. **Open the browser by resolved executable path**, and verify the window.
   ```bash
   powershell -NoProfile -Command "Start-Process 'C:\Program Files\Google\Chrome\Application\chrome.exe' -ArgumentList 'http://localhost:3210/'"
   powershell -NoProfile -Command "Get-Process chrome | Where-Object {$_.MainWindowTitle} | Select-Object -ExpandProperty MainWindowTitle"
   ```
   In this bash-on-Windows shell `cmd //c start "" "C:/Program Files/.../chrome.exe" "url"` mangles the path (`'hrome' is not recognized`) — use PowerShell `Start-Process` with a native backslash path. Same for `start firefox`: it fails silently when the exe is not on PATH, so locate it first (`ls "/c/Program Files/Mozilla Firefox/firefox.exe" "$LOCALAPPDATA/Programs/..."`) and read the window title back before claiming success. If the user's preferred browser is absent, launch an installed one and say which, in one line.

7. **Match the address to the requested exposure.** For local review use `HOST=127.0.0.1 PORT=<free-port> npm start` when supported; give the loopback link and state that friends cannot join from other devices. Do not publish or widen the listener without permission. For requested LAN play, confirm the listener accepts connections on the adapter address before reporting it: `ipconfig | grep -A1 -iE 'IPv4'` and hand over the private LAN address (`10.x`, `192.168.x`, `172.16-31.x`). Flag VPN/tunnel prefixes (e.g. `26.x` Hamachi/Radmin) as *not* the game address — the user will otherwise share the wrong one.

## Playable tabletop previews

- For the multiplayer web app, read `PLAN.md` and `PROGRESS.md` in the Git checkout first, not a sibling prototype. Run existing checks without modifying or adding tests unless the user explicitly approves. Keep goals and binding rules in `PLAN.md`; record implemented behavior, how it works and verified limits in `PROGRESS.md`. Link to the branch for current state rather than pinning a soon-stale commit. For each completed change, update the applicable document, commit only the reviewed change and push to GitHub `main` unless the user requests local-only work. This triggers production: follow `cloudflare-workers-free-release` to verify it. Launching an unchanged preview alone needs no commit.
- For seasonal the multiplayer web app styling, keep the festive treatment on the chooser only. Keep seasonal styling restrained on the chooser screen only; do not carry decorative motion into lobbies or active game views. Verify both card links and the shared header after navigation; hidden chooser markup may still be present on a game route.
- Carry the home screen’s base typography and palette through the lobby and table. Avoid system emoji throughout, including decorative symbols that phones render as emoji; use supplied artwork, CSS indicators and text labels. Verify long names, visible statuses and touch targets at narrow widths. On laptop screens prioritize the shared play area and the active player's board over header space; other boards can continue below the fold. For the multiplayer web app scoring, animate only the viewer's placements at roughly half a second each, highlight both scoring axes and show the gain, then the separate floor deduction before updating the total. Update opponents immediately. Leave empty supply discs unlabeled. See `references/tabletop-practice.md` for selected-state layout and motion checks.
- In every the multiplayer web app network game and expansion, keep «Скопировать ссылку» beside the room code in both lobby and game. Send guests straight to the invited room with only a name to enter; restore a saved seat for that exact room before considering the last active room. Never share seat credentials or offer invitations in solo mode. See `references/tabletop-practice.md` for invitation and recovery checks.
- Keep the night layout as the geometry baseline for both Azul palettes; switching themes must recolor the table without moving controls. Cover missing motion across the chooser, forms, expandable settings and live table, but animate state changes rather than every redraw. Respect reduced motion and conceal private information immediately.
- Put navigation, rules, expansion rules and credits directly in the persistent header. For the multiplayer web app, make «Правила» open readable in-game rules in Russian, not an external PDF; keep official sources as optional links inside the panel. Match the existing Secret Hitler dialog pattern across games: smooth enter/exit, a sticky visible «Закрыть ×», Escape, backdrop dismissal and focus return. Verify on entry and at the table at narrow and desktop widths; see `references/tabletop-practice.md`. Keep election history open below the table, newest first, from the first result onward.
- Seat players clockwise on every viewport. Select eligible players directly at their seats, not from a duplicate list. Show the supplied warm-tinted president placard immediately on turn change and the chancellor placard on nomination, not after approval. Deal ballots face down, flip together after everyone votes, then reveal a prominent failure meter on the board starting at the first failure. See `references/tabletop-practice.md` for geometry, timing and reset checks.
- When solo testing is requested, expose «Играть с самим собой · тест» at entry and in the lobby. Open the direct practice URL and let one person drive every seat in one tab, not watch bots. Verify exit restores the original room; state whether reload resets practice. See `references/tabletop-practice.md` for implementation and browser checks.
- When adapting a game for the multiplayer web app, keep lobby, table and controls in the app's design; treat the illustrations as a separate layer. When the user asks to preserve the card art, do not silently substitute, restyle or regenerate it. Verify the actual rules variant, playable source and rights to the code and each asset set before choosing what to port; a public repo or free print-and-play download does not establish web-publication rights, and a personal project on a public URL is still public hosting. Separate local staging from publication. If the requested deck cannot be used, present the blocker and get approval before substituting a deck or shipping a different variant. Retain applicable credits, source, change disclosures and license in the game UI. See `references/tabletop-practice.md` for source and deck verification.

## Pitfalls

- **Never restart a server the user may be using** just because you did not start it. If the app keeps state in RAM (rooms, sessions, lobbies) a restart destroys it — say that and offer to hand it over to a managed process instead of doing it silently.
- **A 200 status is not verification.** Verify content: hash, `<title>`, or a known file. Report the check you ran, not just "it works".
- **Do not end on "I started it".** End on: the hash/HTTP proof, the window title, and the URLs.
