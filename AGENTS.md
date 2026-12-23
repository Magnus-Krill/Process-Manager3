# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

**Auto-update rule:** Keep this file current. After any session that adds a feature, fixes a bug, or changes a convention, update the relevant sections before finishing.

## Commands

```bash
# Install globally (required for `pm3` CLI)
npm install && npm install -g .

# Run the daemon directly (without detaching)
node daemon/index.js

# Run the CLI without global install
node cli/index.js <command>

# Start daemon in dev mode (auto-reload)
npm run dev   # uses nodemon
```

There is no automated test suite. The `test/` directory holds standalone scripts for manual testing (cpu-stress, crash-test, memory-leak, etc.) run via `pm3 start test/<script>.js`, plus three assertion checks run directly with node: `chart-accuracy.js`, `mem-ui.js` and `dashboard-perf.js`. CPU display conversion and raw-history preservation are checked with `node test/cpu-ui.js`.

## Architecture

**Communication model:** CLI → HTTP REST → Daemon → `child_process.spawn` → managed processes. The dashboard receives live updates via Socket.IO, with HTTP polling as a fallback (5 s interval) for environments where WebSocket upgrades are blocked (e.g. Umbrel's reverse proxy).

**Two runtime components:**
- **CLI** (`cli/index.js`): Commander.js program. Each command calls `ensureDaemon()` (auto-starts daemon if not running), then makes HTTP requests to the daemon's REST API.
- **Daemon** (`daemon/index.js`): Express + Socket.IO server on port 4926. Serves the REST API, static dashboard (`/dashboard`), and pushes real-time events to connected clients. Writes its PID to `~/.pm3/daemon.pid` on startup. Listens on `0.0.0.0` so it is reachable from outside localhost.

**Core modules:**
- `core/processManager.js` - all process lifecycle logic. Maintains two stores: the JSON persistence (via `storage`) and the in-memory `runtime` map (`{ proc, config, watcher, memCheck }`). Process identity flows by **name** internally; the CLI resolves names/IDs via `resolveProcess()`. Processes are spawned with `stdio: ['pipe', 'pipe', 'pipe', 'ipc']` - the pipes so stdin can be written to at runtime, the IPC channel for the opt-in agent - and `detached: true`, so each child leads its own process group and `_killTree()` can signal `-pid` to take down grandchildren (an `npm start`'s node, a shell wrapper's worker) instead of orphaning them. Nothing PM3 spawns dies with the daemon on its own: `stopAll()` stops every child and waits for it, and the daemon's SIGTERM/SIGINT handler awaits that before exiting. It flags each stopped record with `resurrect: true` so `resurrect()` restores exactly the set that was running; a hand-stopped process has no flag and stays down. `_handleControl()` serves the agent's `stop`/`restart` requests: the target defaults to the **sending child**, resolved from the `child.on('message')` closure rather than from anything in the message, so an app can act on itself without naming itself and cannot name a process it is not. A stop needs no `autorestart` change to stick - `stopProcess()` writes `STATUS.STOPPED` to the record, which both the `exit` handler and `resurrect()` already honour; `disableAutorestart` is opt-in precisely because it outlives the stop.
- `core/memDetail.js` - per-process memory split (`rss`/`heapTotal`/`heapUsed`/`external`/`arrayBuffers` + derived `native`), rolling 1 h history, two transports. Polled on its own 12 s schedule from `daemon/index.js`, never on a UI tick.
- `agent/pm3-agent.js` - optional zero-dependency module the target app imports (`agent/index.js` re-exports it). Apps load it via **`require(process.env.PM3_AGENT)`**: `_spawnProcess` puts `require.resolve('../agent')` into every child's env as `PM3_AGENT`, because `npm i -g pm3` puts the CLI on PATH but leaves the package unresolvable - Node never searches the global `node_modules` root, so a bare `require('pm3/agent')` throws and the app degrades to a silent no-op. The path is injected at spawn time, never persisted to `processes.json`, alongside `PM3_NAME` (cosmetic - for the app's own log lines; PM3 never trusts it to identify the sender). Two message families over the same channel: `mem-request`/`mem` (handled by `memDetail`) and `control`/`control-ack` (handled by `processManager._handleControl`). Reporting degrades to a silent no-op outside PM3, but `stop`/`restart` deliberately do **not** - they resolve `{ ok: false, error }`, because an app that reports "stopped" while still running is worse than one that fails loudly. Documented in `agent/README.md`, which is public API.
- `storage/index.js` - JSON file persistence layer for `~/.pm3/processes.json`, `~/.pm3/issues.json`, and log files under `~/.pm3/logs/`.
- `issues/index.js` - persistent crash tracker; writes to `~/.pm3/issues.json`. Issues are never auto-deleted.
- `config/userConfig.js` - user config backed by `~/.pm3/config.json`. The `SCHEMA` object is the single source of truth for valid keys, defaults, and types. Number values below `-1` are rejected; `-1` means unlimited/no limit.
- `config/constants.js` - ports, file paths, `STATUS` and `SEVERITY` enums. Port is `4926` by default, overridden by `PM3_DAEMON_PORT`. `PM3_HOME` defaults to `~/.pm3` but resolves to the invoking user's home when run via `sudo` (reads `SUDO_USER` + `getent passwd`).
- `daemon/launcher.js` - spawns the daemon detached and polls `/api/ping` until it responds. Also handles `stopDaemon()`.
- `dashboard/public/index.html` - single-file Liquid Glass web UI, served statically from the daemon.

**Process state machine:** `starting → running → (crashed | stopped | restarting)`. The `runtime` map holds live `ChildProcess` handles; `storage.loadProcesses()` / `saveProcesses()` handles persistence. Stats are polled every 2 s and broadcast to Socket.IO clients. On Linux CPU, memory, network and sockets sum the managed process and all its descendants (`_processTrees()` walks parent PIDs in `/proc`, `_treeUsage()` feeds them to `pidusage`); `ownMemory` and `children` keep the main process apart, and `memDetail` still describes the main process only.

**Issue capture triggers:**
1. Non-zero exit code from a managed process
2. `Error:`, `Exception`, or `FATAL` appearing in stderr
3. Spawn failure (caught via `child.on('error', ...)` - the handler is mandatory; without it Node.js would throw an uncaught exception and crash the daemon)

## Key conventions

- Process lookup always goes through `resolveProcess(nameOrId)` - supports both name strings and numeric IDs.
- The daemon emits internal events via a Node.js `EventEmitter`; `daemon/index.js` bridges these to Socket.IO with `emitter.on('X', data => io.emit('X', data))`. Log events are an exception: they are batched in a 50 ms window and emitted as `log:batch` (an array) to prevent WebSocket flooding under high-output processes.
- `autoSave` config key (default `true`) causes the CLI to call `/api/save` after every mutating command. The save path (`PATHS.processes`) is printed in the CLI output.
- Environment variables `PM3_HOME` and `PM3_DAEMON_PORT` override all path and port defaults from `constants.js`.
- When run as root via `sudo`, `constants.js` resolves `PM3_HOME` via `SUDO_USER` so both user and sudo share the same data directory. The `startup` command uses `SUDO_USER` for the `User=` field in the systemd service file so the daemon always runs as the real user.
- The `unstartup` command checks `process.getuid() === 0` before attempting systemctl operations. If not root it prints the sudo command and exits - no PolicyKit prompt is triggered.
- Numeric config values: `-1` = unlimited (no limit), `0` = none/disabled, positive integers = explicit limit. Values below `-1` are rejected in both `userConfig.set()` and the dashboard `saveConfig()`.
- `maxRestarts === -1` means infinite restarts. The restart guard in `processManager.js` is `maxR === -1 ? true : restartCount < maxR`.
- `memoryLimit`: `-1` and `null` both mean no memory monitoring. The check is `memoryLimit && memoryLimit > 0` and measures the whole process tree, like the dashboard.

## Script / command detection (CLI `pm3 start`)

The `start` command resolves scripts in this order:
1. If the argument has a known extension (`.js .mjs .cjs .sh .py .rb .pl`) → resolve to absolute path, use parent dir as cwd.
2. If the argument is a single word and exists as a file on disk (`fs.existsSync(path.resolve(script))`) → treat as a local executable, resolve to absolute path.
3. Otherwise → passed as-is to `spawn` (looks up `PATH`), cwd is `process.cwd()`.

`parseCommand` in `processManager.js` uses `path.extname()` (not `split('.')`) to extract the extension, so absolute paths without dots (e.g. `/home/user/app/launch`) are handled correctly.

## Dashboard rendering cost (read before touching the CSS)

The dashboard used to pin a desktop GPU at ~50% while merely sitting open. **The target is that an idle dashboard produces as few frames as it can — the status pulses are the only thing allowed to produce any.** `node test/dashboard-perf.js` enforces the invariants below; run it after any CSS change.

- **Nothing animates smoothly, forever.** Two separate offenders originally. Three ~600px `.blob` divs carried `filter:blur(80px)` on an infinite `translate + scale` animation — scaling a blurred layer re-rasterises the blur every frame. And every pulse ran at 60fps indefinitely. The blobs are now `#bg`, one fixed div painting radial gradients (a blurred radial gradient is just a softer radial gradient).

  The pulses came back, stepped. Measured on an AMD iGPU at 1080p with 23 running processes, the cost of an animation is per **frame produced** — not per element, not per pixel changed. Promoting the dots to their own compositor layers with `will-change:opacity` changed nothing (15.04% vs 15.06%). The only lever that works is making fewer frames differ, because the compositor skips frames where no animated value changed:

  | pulse | updates/s | GPU |
  |---|---|---|
  | none | 0 | 0.00% |
  | `steps(6)` | 3 | 2.02% |
  | `steps(12)` | 6 | 2.33% |
  | `steps(20)` | 10 | 2.99% |
  | smooth | 60 | 15.06% |

  Sublinear, with a ~1.5% floor for animating at all, then ~0.15% per extra update/s. `steps(N)` is picked per duration to land near 10 updates/s, which reads as a smooth pulse at a 5px dot. `test/dashboard-perf.js` fails on any infinite animation lacking `steps()`.

- **Glass without a filter.** Every one of these surfaces sits on `#bg`, a smooth static gradient — and blurring a smooth gradient returns the same gradient. The blur was paying full GPU price for no visible pixels. `--pane` (a translucent tint gradient) replaces `backdrop-filter` on `.card`, `.stat-pill` and `.navbar`; the border and inset highlight already supply the edge. Matching the old look is a colour-balance job, not a blur job: `--pane` averages the old `--g1` alpha, and `#bg` had to be strengthened to compensate for the missing `saturate(2.4)` boost. Sample pixels against a pre-change screenshot rather than eyeballing.
- **One backdrop-filter in the whole file**, on `.modal-overlay`, which is `display:none` until a modal opens. `display:none` is not a cheap render, it is *no* render: no layer, no backdrop snapshot, no blur pass. This is also why no JS-side "only mount the modal when open" machinery is needed, and why switching it to `transform`/`opacity` would be a regression — that would keep the overlay in the render tree permanently.
- **Modals are near-opaque** (`--modal-bg`, 0.975) in both themes. They are read, not admired; the translucent version was genuinely hard to read in dark mode with the process table showing through.
- Responsive tiers: `@media (max-width:1024px), (hover:none)` halves the overlay blur (catches a landscape iPad, wider than 1024px but still a phone-class GPU); `@media (max-width:640px)` swaps the panes for opaque `--surface` and drops the overlay blur entirely, since a full-screen phone modal covers the overlay anyway.
- **A hidden dashboard costs the daemon nothing.** This is a two-sided contract, and the client half is the load-bearing part: `_pauseLive()` **disconnects the socket** rather than merely ignoring events, because `io.engine.clientsCount` is the only signal the daemon has that anyone is watching. Ignoring events client-side would leave the daemon polling and broadcasting at full rate into the void.

  Daemon-side, `_watched()` gates all three dashboard-feeding loops. None of them enforce anything — memory limits run on their own per-process `memCheck` interval in `processManager`, untouched — so unwatched they degrade rather than stop: stats 2 s → 10 s (so `pm3 list` stays seconds-fresh), memDetail 12 s → 60 s (an overnight leak is exactly what you want in the history when you come back), and the system broadcast is skipped outright since its only consumer is the socket. `GET /api/system` computes the same figures on demand, and the net/disk delta pollers already discard gaps over 15 s, so a resumed dashboard shows a correct rate rather than a spike covering the idle period.

  Measured daemon CPU, 8 managed processes: **1.90% watched, 0.42% open-but-hidden, 0.40% with no client at all** — a backgrounded tab is now indistinguishable from a closed one. On resume, `_resumeLive()` re-syncs via `loadInitialData()` (nothing is lost; issues and process state are persisted) and re-reads the log tail from disk, since socket-streamed lines stopped arriving. Live toasts are missed while hidden, which is the point.

  `document.hidden` covers a background tab, a minimised window and another workspace. A window merely *covered* by another is still "visible" to the browser on most Linux setups, so that case keeps running — the browser, not the page, decides.
- `fetchSystem()`, the issues poll and `_pollLogsIfStale()` all return early on `document.hidden`, alongside the `visibilitychange` handler that tears down the modal tick timers.
- Verify visual changes by screenshotting the served dashboard: `firefox --headless --profile <tmpdir> --window-size=W,H --screenshot out.png http://127.0.0.1:4926/dashboard/`. Three gotchas, all verified: **headless Firefox does not render `backdrop-filter`** (a box with and without it rasterises identically), it reports `hover:none` so the touch media query always matches regardless of window size, and it captures at `load`, so anything behind a CSS entry animation (`modalIn`) is caught at opacity 0. To shoot a modal or a non-default tab, serve a temporary same-origin harness page that iframes `/dashboard/`, injects `*{animation:none!important}`, and calls `switchTab()` / `openStartModal()` from the iframe's `onload` — then delete it.

### Measuring it for real

Guessing at GPU cost wasted a round. On this machine (AMD iGPU, `amdgpu`) the honest measurement is per-process engine time from fdinfo — sum `drm-engine-gfx` across a process tree, twice, and divide the delta by wall time:

```bash
for f in /proc/$PID/fdinfo/*; do grep -h drm-engine-gfx "$f"; done   # ns, monotonic
```

Drive it with a real windowed Firefox on a throwaway profile (`firefox --profile /tmp/x --new-instance <url>`) — **headless renders in software and always reports ~0%**, so it cannot measure this. Always take `about:blank` as the floor and a deliberately heavy page as the ceiling, otherwise you cannot tell a fixed page from a broken rig. Measured, 1400×900, 12 s samples:

| page | GPU |
|---|---|
| `about:blank` | 0.1% |
| current dashboard | **0.4%** |
| dashboard, blobs removed but `.status-running` still pulsing | 101% |
| original dashboard | 135% |

The middle row is the important one: removing the animated blobs alone bought only 137→101, because one infinite animation is enough to keep the compositor at 60fps. Both had to go.

### The dark theme's colour is baked in, and cannot be eyeballed

Dropping `backdrop-filter` took `saturate(2.4)` with it, and saturation multiplies chroma — so the loss was far larger in dark mode (a near-black base with a faint hue) than in light. The boost now lives in the `[data-theme="dark"]` gradient stops, which is why they look absurdly saturated read as hex (`#0a1242`, not `#060c18`). Do not "correct" them toward black.

**Do not reconstruct the old look by emulating `backdrop-filter` with a plain `filter`.** That trap cost a round here: a harness that painted the backdrop twice — once plain, once through `saturate(2.4) brightness(1.03)` — reported the original dark card as `(21,33,93)`, a rich blue. The real thing measures `(25,28,42)`, nearly monochrome. Tuning to the emulated number produced a UI that read as blue-tinted rather than dark.

The reference has to come from a real render. Headless cannot supply it (no `backdrop-filter`), so: serve the old file from the local daemon via `git stash`, open it in a real windowed Firefox on a throwaway profile in `--kiosk`, and capture with `spectacle -b -n -a -o out.png`. Drive theme and modal state through a temporary same-origin harness page under `dashboard/public/` that iframes `/dashboard/`, seeds `localStorage['pm3-theme']` *before* the iframe loads, injects `*{animation:none!important}`, and calls `switchTab()` / `openStatsModal(name)` on `onload` — then delete it. Charts need ~60-80 s of accumulated history before they render anything but "No data yet…". The current dark theme has no `backdrop-filter` on cards at all, so once you are only comparing new-vs-new, headless is accurate again and much faster.

### The dashboard is served per-host

Each PM3 daemon serves `dashboard/public/index.html` from *its own* install. Updating this checkout changes nothing for a browser pointed at another machine's daemon. Two rounds of "it's still high" turned out to be exactly that — the open tabs were served by other hosts on the LAN still running older copies. Before re-optimising anything, check what the browser is actually connected to (`ss -tnp | grep 4926`) and diff the served HTML (`curl -s http://HOST:4926/dashboard/ | grep -c 'class="blob'`), rather than assuming it is this file.

### Rejected optimisations (do not retry)

- **A WebGL/shader blur.** A fragment shader cannot sample the DOM behind an element; there is no API to hand the page's composited backdrop to WebGL. `backdrop-filter` *is* the GPU shader path, run by the compositor with the texture already in VRAM. A canvas reimplementation would be strictly slower, and the page now needs no runtime blur at all.
- **Splitting the tabs into separate preloaded HTML files.** "Preloaded" means the same total DOM in memory, plus four requests and a loader. Inactive panels are `display:none` today, which already costs zero layout, paint and composite — there is nothing left to save, and tab switching is already a single class toggle.
- **Rewriting the dashboard in another language.** The cost was compositing CSS surfaces, not executing JS. Nothing that compiles to WASM changes what the compositor does with a `backdrop-filter`, and the page's JS was never the bottleneck. (For the record, the project contains no Python: the daemon and CLI are Node.js.)

## Dashboard features

- **Responsive**: phones and tablets are first-class. The navbar collapses (wordmark → bolt icon, tabs scroll horizontally, "＋ New Process" → "＋" via `.btn-lbl`, `.nav-sys` chips hidden ≤1024px since the same numbers live in the System tab). Below 1100px the process table gets a `min-width` and scrolls sideways instead of wrapping script paths into a six-line column; below 900px its first column is `position:sticky` so a RAM figure always has a name attached. Modals go full-screen below 640px. Inputs are bumped to 16px there because iOS zooms the page in on anything smaller.
- **Favicon** is an inline SVG data URI in `<head>` (the same ⚡ mark as `.nav-logo-icon`) — no extra request, no binary in the repo.

- **Per-process memory modal** (`proc-mem-modal`, click the **RAM cell** in the process table): standalone memory view for one process - stacked `heapUsed`/`external`/`native` chart seeded from `GET /api/processes/:name/memory` (up to 1 h) then appended live from `stats:update`, the full split grid, source/lag/GC/handles line, and tracked structures with per-structure "Measure size". Reuses `_memSplitDetailHtml(p)`. The native band is **omitted entirely** (not plotted as 0) when `native` is not derivable, with a note saying so. All other stat cells (CPU, Net↓, Net↑, Sockets) still open the combined Stats modal.
- **Stats modal** (click a CPU cell or the ⚙ gear → Stats): compact 2+3 grid layout - CPU and RAM charts side-by-side (full height), then Connections / Net↓ / Net↑ as three mini charts (H=56) in a row, then a 3-column stat grid. All five charts use the 3-minute rolling window (90 × 2 s). The modal structure is built once on open; only SVG paths and text are updated every 2 s so pointer event listeners survive the refresh cycle.
- **Chart crosshair**: touch and mouse compatible via pointer events. Tap/click anywhere on a chart to **pin** the crosshair; the bar stays at that position and the value updates live as new data arrives. Hovering (mouse only, while unpinned) shows a preview. Pinned state: crosshair turns thicker and the tooltip gains a yellow border. Implemented via `_attachChartHover()`. The crosshair and tooltip are siblings of `.chart-wrap` (not inside it) so they survive SVG re-renders. The bar snaps to the x of the sample it is reporting, so bar and tooltip cannot disagree. After each chart re-render `_tickStatsModal` calls `area._refreshTip()` to update the pinned value.
- **Bezier sparklines**: `renderChart(values, color, chartId, unit, chartH)` produces SVG paths using catmull-rom → cubic bezier conversion (`_smoothPath`), with horizontal grid lines at 25/50/75/100% of max and right-side y-axis labels. `chartH` defaults to 84; pass 56 for compact mini charts.
- **Chart geometry is shared, do not re-derive it.** `CHART_W` (660), `CHART_PAD_R` (36), `CHART_CW` and `CHART_DATA_FRAC` are the single source of truth: data occupies viewBox x `0..CHART_CW`, the remaining `CHART_PAD_R` is the y-label gutter. `_chartSampleX(i, n)` gives the x of sample `i`. Any code that maps pointer position to a sample **must** go through `_chartPlotBox(area)`, which measures the `<svg>` rect (the `.chart-wrap` border+padding inset differs per chart) and multiplies by `CHART_DATA_FRAC`. Mapping over `area.getBoundingClientRect().width` instead puts the crosshair up to ~46px right of the data it reports.
- **`_smoothPath` clamps its control points** to each segment's own y range. Unclamped catmull-rom overshoots ~12px past a 72px plot band on spiky data, drawing CPU above the 100% gridline and the area fill below the baseline. `renderChart` also clamps values to the axis max and maps non-finite samples to 0 (one `null` used to make `max` NaN and blank the chart).
- **Number formatting**: `_chartNum(v, unit)` for both gridline labels and tooltips. Plain `Math.round` labelled every gridline "0" on idle network charts (max < 2 KB/s).
- **Chart check**: `node test/chart-accuracy.js` extracts the pure chart functions from `index.html` and asserts no bezier overshoot, crosshair↔sample round-trip, label formatting, value clamping, and that labels stay in the gutter. Run it after touching chart code.
- **Memory UI check**: `node test/mem-ui.js` extracts `renderStackedChart`, `memSubtitle` and `_memSplitDetailHtml` and asserts the bands really stack, subtitles carry memory (never CPU), and a missing split degrades to RSS + a note instead of a derived `native`. Run it after touching the memory modal.
- **Modal widths** all live together, immediately after `.modal`, because they have the same specificity and source order decides: base `.modal` 760px, `.modal-wide` 1020px, `.res-modal` 1080px, `.mem-modal-wide` 1360px. `.res-modal` used to sit *above* `.modal` and therefore silently never applied — every resource modal rendered at the base width. It is now below and does apply, which was the point: those are the densest views in the app. No element carries two of these classes, so they cannot fight.
- **Chart y-axis labels are HTML, never SVG `<text>`.** The chart SVG is `preserveAspectRatio="none"` — a fixed 660-unit viewBox stretched to whatever width the container has. That is correct for the plot and fatal for text: non-uniform scaling smears the glyphs horizontally, and the distortion grows the further the container is from 660px, so widening the modals made it worse. A nested `<svg>` with `meet` fixes the distortion but then scales the text *down* with the chart, which left the 56px mini charts with ~5px labels clipped mid-word. `_chartYLabels` emits absolutely-positioned HTML spans instead, at a fixed CSS size. Two consequences worth keeping: the unit is rendered on the **top label only** (four copies of " KB/s" overflow the gutter and push the numbers back over the plot), and charts under `CHART_MIN_H_FOR_LABELS` (70px) render no labels at all — their header already prints value plus min/avg/max. The gutter stays reserved either way so `CHART_DATA_FRAC` and the crosshair maths are identical for every chart.
- **Stacked chart**: `renderStackedChart(series, chartId, chartH)` reuses `_smoothPath` / `_chartSampleX` / `CHART_*`. Bands are cumulative and painted top-down so they layer opaquely. Used for `heapUsed` / `external` / `native`.
- `_renderMemProcList()` preserves `scrollTop` across its innerHTML replacement, which is what allows the list to keep refreshing while a row is expanded (it no longer freezes on `memExpanded`). A deep-size measurement in flight suppresses the refresh via `_measuringStructure`.
- **Network overview** (System tab): shows real-time download/upload speeds with rolling sparklines. Daemon tracks per-interface byte deltas via `si.networkStats()` and emits `rxSec`/`txSec` in every `system:update` Socket.IO event.
- **Per-process socket count**: `updateStats()` in `processManager.js` reads `/proc/<pid>/fd/` on Linux after each pidusage poll and counts socket-type file descriptors. Stored as `connections` on the process object. History tracked in `procHistory[name].conn[]` and shown as a sparkline in the Stats modal.
- **Log line splitting fix**: stdout/stderr `data` event handlers split multi-line chunks by `\n` and give each sub-line its own timestamp. Prevents stray `}` (or any orphaned continuation lines) appearing without timestamps in the log view.
- **Log filter bar** (in the log terminal header): All/Out/Err stream selector, free-text search filter (`#log-search`), and timestamps toggle (⏱). All controls call `reRenderModalLogs()` which re-renders from the `modalLogLines` buffer. Live `socket.on('log', ...)` events are also filtered before display. `closeLogsModal()` clears the buffer.
- **Edit modal** (⚙ gear button in process row): has a live stats strip at the top (Status, CPU, RAM, Net↓, Net↑, Sockets) that refreshes every 2 s via `editModalTimer`/`_tickEditModal()`. Below the strip: rename, change maxRestarts, memoryLimit, autorestart. Calls `PATCH /api/processes/:name`. Name changes are handled in `updateProcess()` in `processManager.js` (runtime map key rename + log file rename).
- **CPU display scale**: the Processes header, process Stats modal and CPU modal switch process percentages between Global (default, 100% = all logical CPUs) and Per core (100% = one logical CPU). Saved per browser in `pm3-cpu-scale`; raw API values and histories stay unchanged. Managed `pidusage` values are per-core; Linux system-process values are already global. The System overview and individual core bars keep their original bases. Per-core process charts scale to `100 × logical CPUs`.
- **Process table columns**: Name | Status | CPU | RAM | Net↓ | Net↑ | Sockets | Uptime | Restarts | Issues | Actions. ID and PID columns have been removed.
- **Stdin input bar**: appears at the bottom of the Logs modal when the selected process is `running`. Sends text to `POST /api/processes/:name/stdin` which writes to the process's stdin pipe. Up/Down arrow keys cycle command history (last 50). The bar is hidden automatically when the process stops/crashes via the `process:update` socket handler.
- **Issue cards** use `data-id` attributes + event delegation on `#issues-list` - never inline `onclick` with user data (stack traces containing `<anonymous>` break HTML attribute parsing).
- **HTTP fallback**: `loadInitialData()` fetches processes and issues on page load. A 5 s polling interval also refreshes issues for environments where Socket.IO is unavailable.

## Per-process memory split (`core/memDetail.js`)

Answers "is this RSS in the JS heap or outside it" - `pidusage` only sees RSS, so the numbers must come from inside the process.

- **Transport B (preferred): the agent.** The app calls `require(process.env.PM3_AGENT).attach()`; the agent replies to a `__pm3: 'mem-request'` IPC message with `process.memoryUsage()`, tracked-structure counts, event-loop lag and GC stats. The agent **must** `process.channel.unref()` - a `process.on('message')` listener refs the IPC channel and would otherwise stop the host app from ever exiting (verified: an instrumented short-lived script still exits under PM3).
- **Transport A (fallback): SIGUSR1 + CDP.** Only for Node children - `_isNodeChild()` gates it because SIGUSR1's default disposition is *terminate*, so probing a bash/python child would kill it. The inspector URL is read from the `Debugger listening on ws://…` line on the child's **stderr**, which gives the real port for that exact pid (the plan's `/json/list` approach can't tell whose inspector is whose).
- **The inspector is closed after every read** via `Runtime.evaluate` of `CLOSE_EXPR`, which prefers `process.getBuiltinModule('inspector')` (Node ≥ 22.3, works in **both CJS and ESM**) and falls back to `require('inspector')` then `process.mainModule.require('inspector')` for older Node. Measured: a second process's SIGUSR1 does *not* fall forward to 9230, it fails with `address already in use` - so without closing, only the first Node process would ever report. Closing also keeps the RCE surface open for ~100 ms per read instead of for the process's lifetime. `process.mainModule` is undefined for an ESM entry point, which is why `getBuiltinModule` must come first (verified against a real `.mjs` child: port released, second ESM process then acquires it).
- Sessions are serialised through `_serial()` (one inspector at a time). Node's own `Debugger listening/attached/ending` chatter is filtered out of the app's error log by `isInspectorNoise()` - PM3 provoked it, the app did not.
- **`native` has three tiers** (`nativeBound` field), because `rss - heapTotal - external` alone went negative on 33% of measured samples (114 samples, 6 processes):
  1. `rss - heapTotal - external >= 0` → **exact**, `nativeBound: 'exact'`.
  2. else `rss - heapUsed - external >= 0` → **upper bound**, `nativeBound: 'upper'`. `heapTotal` is *reserved* address space; `heapUsed` is definitely live, so subtracting it subtracts less and bounds native from above. This rescued every V8-slack sample (JS-leak process: 7/19 null → 0/19).
  3. else (`external` alone exceeds RSS) → `native: null`. Not a failure to answer: `external` counts Buffer bytes that need not be resident, so the memory is in **buffers, not native addons** - `nativeNote` says exactly that.
  Measured after the change: 68% exact, 6% bounded, 25% n/a-but-explained. Never 0, and an upper bound is always rendered with a `≤` so it cannot read as a measurement.
- History is kept in memory (300 samples ≈ 1 h) and flushed to `~/.pm3/mem-history.json` every 5 min only when dirty.
- Deep size (`v8.serialize(value).length`) is **manual only** - it allocates a buffer as large as the structure it measures. Agent-only; the CDP path refuses rather than guessing.
- The agent reports `{ name, count, bytes? }` and never contents - tracked structures routinely hold tokens and user data.

## API routes added beyond the original

| Method | Path | Description |
|--------|------|-------------|
| `PATCH` | `/api/processes/:name` | Update name, maxRestarts, memoryLimit, autorestart |
| `POST` | `/api/processes/:name/stdin` | Write a line to the process's stdin pipe |
| `GET` | `/api/processes/:name/memory` | Memory split + rolling history for one process |
| `POST` | `/api/processes/:name/memory/deep` | Deep size of one tracked structure (agent only, on demand) |
