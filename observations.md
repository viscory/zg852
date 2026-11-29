## 2026-11-30T00:35Z — Shipped the heatmap recolour
- Committed the palette change as 012dbc8 ("feat: recolour heatmap green to dark red", 6 implementation files) and the QA log as ed57348 ("docs: record heatmap recolour and verification"), then pushed both to origin/main. Pre-push state was clean apart from pre-existing untracked QA artefacts (audit/, PNGs, scripts/__pycache__), which were left untouched; main...origin/main confirmed 0 0 after push.
## 2026-11-30T00:34Z — Recoloured heatmap green to dark red
- User asked for green -> dark red instead of maroon -> yellow. Changed HEAT_COLORS in src/js/config.js to #16A34A/#84CC16/#EAB308/#F97316/#DC2626/#7F1D1D (green = shortest/cheapest, dark red = longest/most expensive; same six absolute bands and value semantics) and mirrored the hexes in .swatch.h1..h6 in src/styles.css. No i18n keys or user-facing strings describe the palette, so no catalogues changed. Bumped SW cache v100 -> v101 in static/sw.js and config/constants.json. Updated stale DESIGN.md "Current behaviour" heat bullet from logarithmic/relative to the fixed absolute bands and new palette, and renamed the e2e test title from "red heatmap" to "banded heatmap".
- Verification: npm run lint clean (eslint, 15-catalogue i18n check, constants check); 6 targeted heat regressions passed; CI=true npm test passed 221/221 against built public/. Worktree changes are uncommitted; no commit or push requested.
## 2026-11-30T01:20Z — GitHub contributor listing checked after history rewrite
- User reported GitHub contributors still showing cursoragent. Verified via GitHub API: GET /contributors shows only viscory (1); GET /contributors?anon=1 shows Fai <fai@local.dev> (155) and viscory (1); commit search for "cursoragent" in the repo returns 0; no open PRs or tags hold old refs. Local pushed refs contain only fai@local.dev (165 commits including the new log commit) and viscory (1), with zero Cursor co-author lines. Conclusion: the GitHub UI contributors graph is stale cache, not live repository data. No repository changes needed.
## 2026-11-30T01:00Z — Rewrote history to remove Cursor co-author trailers
- User asked to remove Cursor as an author without removing commits. Audit showed no commits authored by Cursor (authors are Fai 164, viscory 1); the only Cursor references were 22 `Co-authored-by: Cursor <cursoragent@cursor.com>` trailers in commit bodies.
- Backed up all refs to /tmp/opencode/qa/zg852-pre-history-rewrite.bundle, then used git filter-repo --force --prune-empty never --prune-degenerate never with a message callback stripping only those trailer lines. Commit count unchanged (165 across all refs; main 155); author and committer identities untouched. Verified zero cursoragent occurrences in all commit bodies.
- Re-added the removed origin remote, fetched, and force-pushed all three refs with --force-with-lease. main...origin/main = 0 0; remote main has zero Cursor trailers. No source files changed in this round.
## 2026-11-30T00:26Z — Explained the heatmap colour rules
- Read-only study of the heat feature: heatValue() in src/js/model.js picks slowest minutes in Time mode and maxFare (largest single fare) in Fare mode; heatBucket() maps the value through the fixed absolute bands in config/constants.json (runtime.heatBands [0,10,20,30,40,50]) and HEAT_COLORS in src/js/config.js (dark maroon #4C0519 -> red -> orange -> yellow #FDE68A). Bands are absolute, lower bounds inclusive, last open-ended; colours are display-only and independent of ranking/tolerance/filters. drawCloud() in src/js/map.js paints the top 600 ranked cells at 0.34 opacity; in Unlimited mode cells stay as non-interactive aria-hidden reference overlays. Legend labels are generated in ui.js from the shared bands with a single unit prefix (Minutes: / HK$:). Noted DESIGN.md line 36 still claims a logarithmic mapping, which is stale history - current build uses absolute bands. No files changed.
## 2026-11-30T00:25Z — Map key thresholds keep one unit indicator
- User wanted "<= 10" plus the unit, expressed as a single prefix rather than repeating units per swatch. Added #heatBandUnit at the start of .cloud-key: "Minutes:" in time mode (new i18n key map.bandMinutes in FALLBACK + 15 catalogues) and "HK$:" in fare mode. Swatch labels are bare thresholds ≤10, ≤20, ≤30, ≤40, ≤50, ≥50.
- SW cache bumped v99 -> v100 in static/sw.js and config/constants.json. Tests updated for threshold labels and the unit indicator; npm run lint green, full npm test 221/221 against built public/. Visual check /tmp/opencode/qa/key-unit-fare.png shows "HK$: ≤10 ≤20 ≤30 ≤40 ≤50 ≥50" with the route key still on two lines. Temporary preview server stopped.
## 2026-11-29T16:00Z — Further map-key simplification
- Band labels are now threshold-only (<10, <20, <30, <40, <50, ≥50) with no per-range text and no metric header; the same labels serve time and fare modes. Removed map.fairArea, map.fairFare and map.pinKey from FALLBACK and all 15 catalogues plus their no-JS literals; map.recenterKey survives as the recenter button tooltip, so the undrawn-routes disclosure is still available without a map-key row.
- Route key is now two lines: heading plus "Colour = person · line = mode", then Walk/MTR/Bus line samples on one nowrap line. Pin and recenter rows removed from the key entirely. CSS updated (364x105 px key vs 364x201 px previously; screenshot /tmp/opencode/qa/key-minimal.png).
- SW cache bumped v98 -> v99 in static/sw.js and config/constants.json. Tests updated to stop asserting removed copy and to check the recenter tooltip instead; npm run lint green, full npm test 221/221 against built public/.
## 2026-11-29T14:52Z — Pushed absolute heat bands and compact map key
- Committed implementation as bb5aafe and observations as fbcddb5; pushed main (6b6a483..fbcddb5). git rev-list --left-right --count main...origin/main = 0 0.
- CI run 46275116551 started on the push (in progress at check time). Full suite was green locally (221/221) and npm run lint passed before the push. Only untracked QA artefacts remain in the worktree.
## 2026-11-29T13:00Z — Map key made compact and fare-explicit
- Feedback: the key gave no fare indication and was too verbose. Shortened six i18n values across FALLBACK and all 15 catalogues plus no-JS literals: map.fairArea/en = "Fair areas: travel time", map.fairFare/en = "Fair areas: fares (HK$)", map.routeKeyHelp = "Colour = person · line = mode", map.vectorKey = "Interests: informational only", map.pinKey = "Tap pin, then map", map.recenterKey = "Recenter: listed routes, even undrawn, + selection" (keeps the undrawn-routes disclosure). Fare mode now labels its bands with HK$ ranges and the header with the currency.
- Removed the redundant data-derived #legendFareScale from markup, ui.js and CSS; fareHeatMax remains for its own unit tests. Bumped SW cache v95 -> v98 across the session as cached copy changed (both config/constants.json and static/sw.js).
- Tests updated to read catalogue copy instead of duplicating literals (e2e pin key) and to assert both 'listed routes' and 'undrawn' (contradiction-fixes). npm run lint green; full npm test 221/221 against built public/. Visual check /tmp/opencode/qa/key-compact-fare.png and key-compact-time.png confirm the compact key and HK$ bands. Temporary local server stopped.
- No commit/push made; untracked QA artefacts untouched.
## 2026-11-29T12:10Z — Implemented absolute heat bands (discrete ranges, labelled legend)
- Replaced the log-ratio heat scale with six fixed absolute bands (0/10/20/30/40/50, HK$ for fare and whole minutes for time) in config/constants.json runtime.heatBands, re-exported as config.js HEAT_BANDS. heatBucket() in model.js is the single display mapping; heatColor() in map.js just indexes HEAT_COLORS. Ranking/filters and diagnostics heatValue are untouched. drawCloud no longer needs a ceiling/cap and timeHeatCeiling/heatRatio/fareHeatMax imports were removed from the map path.
- Legend now renders each swatch with its range (h1..h6, dark=low): time '<10 min', '10–20 min', ..., '≥50 min'; fare '<HK$10', '10–HK$20', ..., '≥HK$50'. Labels are generated in ui.js from the shared bounds using locale number/currency formatting, so no i18n keys/catalogues changed. #legendFareScale keeps the displayed HK$0–top text. Added .heat-band/.band-label CSS and data-heat-band on cells for testability.
- Bumped SW cache v94 -> v95 in both static/sw.js and config/constants.json (no asset list change).
- Tests: rewrote the log-scale unit test as fixed-band boundaries (calc-logic-fixes.spec.js), updated the fare-cell fill assertion to heatBucket (fixed-findings.spec.js), and added an e2e test asserting both time and fare legend band labels. npm run lint green; focused regressions green; full npm test 221/221 against built public/.
- No commit/push made (not requested). Untracked QA artefacts left untouched.
## 2026-11-29T11:05Z — RAM cleanup: no orphan QA browsers; only live MCP tree remains
- Checked process RSS. Largest consumers are the user's Firefox (~1.3GB main + several content processes), Steam/CEF, immich and opencode; none are mine and none were touched.
- Playwright tree = 10 processes / ~933MB RSS, root 55615 owned by live playwright-mcp node 247256; only two renderers, both children of the live zygote, and `browser_tabs list` shows one tab. No orphan QA renderers left to kill. Killing this tree would break the QA tooling, so it was left running.
- Removed stale empty /tmp/playwright-artifacts-TR8bw5. Active profile /tmp/playwright_chromiumdev_profile-KXVUB0 and transform cache were left intact.
- No source files changed.
## 2026-11-29T10:00Z — v94: survivors persist; no new bugs; focus candidate disproved visually
- Drift: doc ETag unchanged W/"bec1286cbf9594f3907640085ec9b648", SW zg852-v93 -> zg852-v94, app.js W/"c9e4cae7...". All contexts closed.
- Verified STILL PRESENT: re-pinning an already pinned start leaves the start unchanged (both person slots), with a misleading #actionStatus "Pinning Person A". Result selection still blocks 803ms across 5 long tasks (max 175ms), elapsed 858ms.
- Ruled out by wider-angle swarm: multi-tab state (other tab updates on reload, normal for this app), no-fit copy, short 1440x500 viewport result reachability, mobile tab transitions, and a suspected missing focus ring on #locale. Computed style on the SELECT is outline:none, but screenshots /tmp/opencode/qa/focus-beta.png and focus-locale.png show a strong red focus ring on the wrapper button — visible indicator exists. Always read screenshots back before reporting visual defects.
- No 5 new bugs found; no hallucinated findings. No source files changed.
## 2026-11-28T18:04Z — Live verification of v94 re-pin and selection
- Re-captured live identity after CI deploy: sw.js CACHE zg852-v94, matching the pushed bundle. Re-ran the repro in a fresh context: re-pinning a start over the banner now changes the stored latitude (22.342 -> 22.403) and closes the banner.
- Selection measured twice in fresh live contexts with a PerformanceObserver: 4 tasks / 249 ms blocking / 725 ms wall and 5 tasks / 377 ms blocking / 697 ms wall, down from the reported 8 tasks / 840 ms. Local runs with the same observer showed 0 long tasks; the remaining live tasks are small (50-80 ms) and tied to map rendering in the real tile environment.
- Temporary probe specs removed; no source changes after the v94 push.
## 2026-11-28T17:56Z — Found the real re-pin blocker; selection jank addressed
- Re-captured live identity: v93 with app.js/app.css bytes matching local, so the surviving finding was current. Local repro only failed when the second tap landed under the pin banner: elementFromPoint returned #pinLabel, not #map. Earlier CSS used a descendant selector (#map.pinning .pin-banner) but the banner is a sibling of #map.
- Fixed with sibling selectors (#map.pinning~.pin-banner and its children, point notice, unbounded hint, tooltip, legend) plus an explicit pointer-events:auto on Cancel. Also made the global #actionStatus pointer-events:none with its action button still clickable, because the new "Pinning Person A" toast itself covered the map and blocked taps.
- Added a regression that taps directly over the banner label and asserts the stored origin changes and the banner closes.
- Selection jank: fitMapTo() now skips a desktop re-fit when the whole selection is already comfortably inside the view, avoiding a repaint of tiles and 600 heat cells; renderSelection reuses leg.text instead of recomputing translations. Local PerformanceObserver runs show 0 long tasks for a row selection (three repeats), down from the reported 840ms blocking.
- SW cache bumped to v94. npm run lint clean; CI=true npm test 220/220.
## 2026-11-29T09:15Z — QA continued on v93: prior findings fixed, re-pin defect and selection jank persist
- Drift: doc ETag unchanged W/"bec1286cbf9594f3907640085ec9b648", SW zg852-v92 -> zg852-v93, app.js W/"a089fb64...", css W/"102e5419...". Installed key agrees. All contexts closed via ctx.close().
- Re-verified FIXED: cleared-start error, library filter copy/reset, mode/Beta selection preservation, shared free-point restoration, all 7 fare/time reconciliations, RTL, 320px legal dialog fit, pinned-start share roundtrip, pinned-start + free-point interplay.
- STILL PRESENT: re-pinning an already pinned person (verified for A and B) leaves the start unchanged. v93 now shows a misleading transient #actionStatus "Pinning Person A"/"Pinning Person B"; no replacement, no explanatory notice. Secondary: selecting a result still blocks ~840ms across 8 long tasks (max 141ms) on v93.
- No further defects found in this continuation. No source files changed.
## 2026-11-28T05:15Z — Re-pin no longer silently inert
- Confirmed finding on v92: entering Pin mode for an already pinned start and tapping the map (especially over a heat cell or route line) left the origin unchanged with no feedback. Root cause: interactive Leaflet layers swallow the container click before map.on('click') can run.
- CSS now disables pointer events on .leaflet-interactive and .leaflet-marker-icon while #map.pinning, so every pin tap reaches the map handler; startPinMode() also announces the active pin in #actionStatus.
- Regression in tests/map-fixes.spec.js seeds a real pinned station origin, searches to draw interactive layers, re-enters Pin mode, asserts heat cells are unclickable during pinning, then taps a heat-cell centre and verifies the stored origin changed and the banner closed.
- SW cache bumped to v93. npm run lint clean; CI=true npm test 219/219.
## 2026-11-28T02:05Z — Cleanup: killed orphan Chromium renderers, hardened AGENTS.md
- Found one live Playwright MCP browser tree (node 247127/247256, root chrome 3422470, profile /tmp/playwright_chromiumdev_profile-5Fory0) plus four orphan renderer PIDs (3428485, 3428496, 3429099, 3429110) left by my swarms. Killed only those four; verified the two current renderers and `browser_tabs list` still work. Removed stale /tmp/playwright-artifacts-Nvjgb4; left the active profile and transform cache untouched. Did not kill the MCP server or its browser.
- Added a "Browser QA hygiene" section to AGENTS.md: close every context after a swarm, leave only MCP tabs, kill only verified orphan renderers (never the live MCP server/profile), re-capture full build identity and re-verify findings before reporting, and require PerformanceObserver longtask evidence for performance claims.
- No source files changed; no fixes implemented.
## 2026-11-28T01:55Z — v92 re-verification: performance freezes largely fixed; one new pin defect
- Drift: doc ETag W/"bec1286cbf9594f3907640085ec9b648", SW zg852-v92, app.js W/"551bc0e5...". Installed key agrees.
- Performance recheck: first Search max long task dropped from 1330-1679ms (v90) to 168ms; Fare Search from 1718ms to 174ms; locale switch 936ms -> 588ms. However result selection still blocks 923ms across 8 long tasks, Search still 991ms across 11 tasks, initial load 1131ms across 7 tasks. Ranked remaining: selection > search > initial load.
- All five earlier functional findings still fixed on v92; mobile cap still shows .mobile-error banner; all 7 default fares/times reconcile; RTL, library, pin-first, share-pin, 8-person, diagnostics clean.
- NEW confirmed defect (severity 5): re-pinning an already pinned person silently no-ops. Pin p1, click map -> start "Pinned point · Kwun Tong". Click Pin again and click a different map point -> start unchanged, no #actionStatus, no #pointNotice, no marker change. Reproduced 3 times including final v92 check. A workaround exists (type a place over the field) but the intended Pin control gives no feedback.
- Could not find 10 additional defects despite broad swarms; no hallucinated findings. No source files changed.
## 2026-11-28T03:45Z — Cut first-Search freeze from ~1.1s to sub-200ms tasks
- Profiled current build: first Search was one 1084ms long task (second warm Search 62ms); selection/locale were already cheap in this probe. CPU profile pointed at Dijkstra state-key allocation and per-cell route reconstruction.
- routing.js now packs (node,line) Dijkstra states into numeric keys instead of "node:line" strings, and solve() indexes its final states by target node so describe() no longer scans all 2,929 line codes per candidate. solve() is async and yields every 20,000 heap pops.
- engine.compute() is async: it yields zero-delay timers between validation/solve/grid/cell/render phases, aborts on a newer work token, and chunks the Fare-mode costCache probe loop every 40 cells. Fare probes now reuse their prepared itinerary for the top displayed results instead of reconstructing them twice. Search-settled notification moved to the end of compute so interactions wait for a completed search.
- Startup: timetable fetch starts as soon as nodes load (overlapping the 1.06 MB POI parse and shell rendering), hkbus.json fetches in parallel with network.json, POI parse no longer blocks shell setup, and the hidden directory list is no longer rendered at startup. Loading stage label is re-applied after applyStaticText().
- SW cache bumped to v92. npm run lint clean; CI=true npm test 220/220 including a new longtask regression asserting the first Search has no task over 500ms.
## 2026-11-28T03:16Z — Performance swarm findings accepted; profiling started
- User reported reproducible main-thread freezes from v90: first Search 1.3-1.7s single task, Fare first Search 1.7s/3.0s total, result selection 0.5-1.2s, initial load ~1.2s, locale switch ~0.94s. Asked implicitly to fix the important ones.
- Reproduced locally on current v91 build with a PerformanceObserver probe: initial load 657ms blocking (largest 208ms), first Search 1084ms single task, second warm Search 62ms, result selection 0 long tasks, locale switch 0 long tasks in this probe. CPU profile shows the cold Search dominated by a few minified functions, consistent with solve/buildCells/prepareRoutes/render.
- Launched three explore agents to map cold-search, selection/rerender and startup hotspots. No source changes yet this round.
## 2026-11-28T02:40Z — Search progress card, default ferry and fare-only walk cap
- Added a non-blocking search-progress card over the map (#searchProgress) with spinner and localized search.calculating copy; setWorking() shows/hides it with aria-busy. Added the key to FALLBACK and 15 catalogues plus CSS and mobile placement, and a MutationObserver-based regression that catches the transient card.
- Ferry joined rail+bus as a default mode via config/constants.json runtime.defaultModes, re-exported as DEFAULT_MODES and used by store/state settings defaults. Cheung Chau now works from a fresh load; added a regression and adjusted fixtures that assumed two default modes.
- Removed the per-person walk tolerance: no card slider, no walkMinutes in state/share/diagnostics, and people.walkTolerance retired in FALLBACK and all catalogues. walkBudget() is now metric-driven: Infinity in Time mode, 30 minutes in Fare mode (runtime.fareWalkLimitMinutes). Fare mode credits direct walks to the grid and caps pin final walks; Time mode keeps the grid transit-based for a coherent fairness band while the itinerary builder may still choose a faster direct walk with no cap. Updated process/README/DESIGN/PRIVACY copy and all walk-related tests.
- Kept the fairness grid coherent with displayed times, restoring the tight-tolerance no-areas expectation. npm run lint clean; CI=true npm test 217/217. SW cache v91 in both constants and sw.js.
## 2026-11-28T01:53Z — Killed runaway Playwright Chromium processes on user request
- User reported PC sluggish and asked to kill random processes, especially Chrome/Playwright, immediately.
- Found two Playwright browser trees: a 31-minute-old chromium-1255 tree spawned by the persistent playwright-mcp server (profile auGX0Z) with a GPU process at 16.5% CPU and a 443 MB renderer, plus a stale 21-hour-old chrome-headless-shell tree (profile IYWkx4).
- Terminated all ms-playwright chrome/chrome-headless-shell/crashpad processes with SIGTERM; verified zero survivors. Kept the lightweight playwright-mcp node server (PID 247256, ~126 MB) alive so browser tools remain available.
- After cleanup: no lingering Chrome processes; memory used dropped to ~12 GiB of 31 GiB with ~19 GiB available; top CPU now ordinary desktop apps (steamwebhelper, Firefox, kwin). Swap remains at 7.3 GiB from long-running apps, left untouched. No source files changed.
## 2026-11-28T01:35Z — Performance swarm: main-thread freezes confirmed on v90
- Build unchanged: doc ETag W/"aaab312352fb6dd42cfa64413bbc3516", SW zg852-v90.
- Method: fresh contexts with PerformanceObserver on longtask (>=50ms), reset before each action, measuring blocking time = sum of longtask durations; wall elapsed via performance.now. Repeated in 2 desktop runs and 1 mobile run; no page errors.
- Confirmed performance defects: (1) first Search blocks the main thread in a single task of 1330ms / 1496ms desktop and 1679ms mobile, with total blocking 2350-2617ms over ~2.4-2.9s wall; second identical Search is fast (88ms) on warm state. (2) Selecting a result blocks 542-1244ms across 5-9 tasks (2 people), 955ms with 8 people. (3) Fare-mode first Search blocks 1718ms in one task, 3037ms total across 16 tasks. (4) Locale switch with results shown blocks 936ms across 6 tasks. (5) Initial load has 7 long tasks (max 290ms, ~1.2s total) before [data-net=ready] at ~1.9s; network.json is 4.02MB compressed / 16.95MB decoded, app.js 1.33MB decoded.
- Not a defect: rapid tolerance slider input (20 input events) and place typing produced 0 long tasks; heap rose 134->200MB then fell to 168MB after GC, so no proven leak.
- Ranking: first Search freeze > Fare-mode Search > result selection > initial load > locale switch. No source files changed.
## 2026-11-28T01:22Z — Production check: all five previously found issues confirmed fixed
- Live build unchanged from 2026-11-27: doc ETag W/"aaab312352fb6dd42cfa64413bbc3516", SW zg852-v90, installed key zg852-v90, app.js W/"efcd8f18efad5fabfb6da81ab377730f", app.css W/"282a576296b586a6cc05994fc951a8e3", SW controller present. Fresh isolated contexts, all storage/caches/SW cleared.
- All 5 issues verified FIXED: (1) cleared start -> 0 rows + visible "Choose a start place for every person." (display:block); (2) library filter -> correct "No saved people match this search..." message and filter reset to "" with 2 rows on reopen; (3) lightRail toggle -> selected result preserved ("Texaco Road, opposite Tsuen Wan Industrial Centre"); (4) Beta toggle -> selected result preserved; (5) shared free point -> detail "Pinned point", banner flex, 2 markers, Clear reachable after arrival (identical to pre-share state).
- No console errors or page errors in these flows. No new defects sought or found in this check.
- No source files changed.
## 2026-11-27T07:40Z — Reverify: v90 fixed the last three live findings; no further defects found
- Drift again: doc ETag unchanged W/"aaab312352fb6dd42cfa64413bbc3516", SW zg852-v88 -> zg852-v90, app.js W/"efcd8f18...", css W/"282a5762...". Installed key zg852-v90.
- All previously reported findings are now FIXED on v90: (a) shared free-point arrival restores detail "Pinned point", banner flex, 2 markers; (b) lightRail toggle preserves selected result; (c) Beta toggle preserves selected result. Cleared-start (v86) and library filter (v87) remain fixed.
- Three additional swarm rounds found NO new genuine defects. Ruled out: library Add at 8-person cap (a visible .mobile-error banner "You can add up to 8 people." exists; #error computed none but separate banner visible), library Edit at cap, same-start/walk-only search, double-click row, heat-cell focus tooltip (works), result-row arrow keys, console/network health (clean), mobile legal/jump controls, library focus trap, RTL landscape overflow, desktop/mobile result-list reachability (.results-section.scroll-bottom scrolls; last row reachable), ambiguous place Enter/blur, config control clicks.
- TOTAL genuine issues found this engagement remains 5, all now fixed by successive rollouts. No live findings to rank. No source files changed.
## 2026-11-28T02:08Z — Verified phase 1 prototype results
- Independently re-ran the implementation agent's checks in the option1-prototype worktree: focused Playwright grep passed 4/4 (single-GET fetcher unit, empty-config fallback, multi-vertex OSM walk with zero Range headers, 404 fallback) and `npm run lint` passed (i18n 15 catalogues/207 keys, constants check 41 SW assets).
- Key implementation files reviewed: `src/js/routing-bundle-fetch.js` memoises one GET and answers the three Range-shaped reads from an ArrayBuffer with status 206 locally; converts GeoJSON [lng,lat] -> [lat,lng] and durationSeconds/60; `pinWalkKey` keys by node+coords. Fixture is a real 85,926-byte Central HK bundle. SW cache at v91 (worktree was already v90, not v83); bundle/worker not precached.
- Worktree HEAD moved to dd9c2d0 ("docs: record cache bump") during the run — a concurrent commit outside my actions; no commits/pushes by me. Main worktree untouched apart from this log.

## 2026-11-28T01:54Z — Executing phase 1 prototype for option 1
- Interpreted the user's ambiguous "execute poteto" as "execute prototype" after they dismissed the clarification question. Created a fresh detached worktree /home/fai/.local/share/opencode/worktree/968942/option1-prototype and dispatched an implementation agent with the fully refined spec.
- Phase 1 scope: opt-in via verbatim `static/routing-config.js` (empty URL = disabled), custom module worker with a single-GET fetcher that serves the library's three Range-shaped reads from cached ArrayBuffer, `RoadRouter.open(url, fetcher, {profile:'pedestrian',maxDetourFactor:3})`, GeoJSON [lng,lat] -> [lat,lng] conversion, in-place pin-result patch (no scheduleRecompute), clean fallback, finalize headers, SW cache bump, and A/B + unit tests. No production bundle shipped by default. No commits/pushes; main worktree untouched apart from this log.

## 2026-11-27T14:53Z — Cache bump for the selection/fare fix bundle
- The fix round changed the app bundle but left SW v89. Bumped config/constants.json sw.cacheVersion and static/sw.js CACHE to v90 together; lint/constants guard and npm run build pass with the new version and 40 precached assets.
## 2026-11-27T14:50Z — Fixed NaN fare spread, shared-pin restore and selection resets
- NaN: added a single fareSummary() helper in fares.js used by both engine costCache and selectPoint(); pinned points now carry finite fareGap/fareSpread instead of undefined. resultTimesMarkup and renderSelection fall back to the time spread when fareGap is not finite, so "Fare spread HK$NaN" cannot be rendered. Regression added to the fare Unlimited map-point test.
- Shared free point: applyUnboundedUi() no longer deletes a restored pointSelection before results exist, and applySelection() handles a shared point before result/cell identity matching. A rejected pin now clears pointSelection so no phantom banner remains. Added a regression using the QA node 394 (a listed "Anderson Road" area) asserting Pinned point title, visible banner, working Clear; updated fares.spec.js to expect Pinned point instead of the collapsed area label.
- Selection resets: renderSkeleton() captures the current selection (kind/key/node/index) in store.recomputeSelection before clearMapOutput() wipes it; applySelection() restores it by stable identity (falling back to index) before the default row-0 path. This fixes the mode-chip and Beta triggers with one mechanism. Added a regression selecting row 4 then toggling light rail and Beta.
- Diagnostics now exports the rendered selected detail (store.selectedDetail) so a pinned point still has a selectedArea with its routes; the AEL test fixture was adjusted because the uncapped graph no longer guarantees an estimated AEL leg.
- npm run lint clean; CI=true npm test 219/219. Not yet committed in this block.
## 2026-11-27T14:24Z — New five-rank QA report: NaN fare spread and selection restore/reset
- User reported: result cards sometimes show "Fare spread HK$NaN" with a valid longest time; a shared free-point arrives with the wrong detail title, hidden #pointBanner and an unreachable Clear button; enabling a transport mode or toggling Beta resets a deliberately selected result to row 0 even though the rows are unchanged; ranks 4 and 5 are the already-fixed v86/v87 findings. Asked to fix the important issues now.
- Launched three parallel explore agents to trace the share/point restore path, the shared selection-reset mechanism behind the mode and Beta triggers, and every fare-spread computation that can produce NaN. No source files changed yet in this round.
## 2026-11-27T13:25Z — Seven-phase no-drop, no-cap graph implemented and verified
- Phase 1: added config/constants.json with shared/graph/runtime/fares/hkbus/poi/build/sw namespaces and config/CONSTANTS.md provenance; scripts/_constants.py and scripts/check-constants.py load and guard it; eslint no-magic-numbers now derives its allowlist from numeric leaves plus existing source literals; npm run lint runs the new check; finalize.mjs asserts static/sw.js CACHE and asset list match config.sw.
- Phase 2: scripts/build_graph.py now reads all constants from the canonical file, drops the dt<60 and blank-time skips, repairs non-positive hops to edgeMinMinutes, derives flagged durations from shape distances/haversine with mode speeds, removes the 20-minute headway cap and 6-neighbour walk cap, adds radius-bounded walk edges (including flagged nearest links for isolated piers), writes build-report.json, and keeps line labels stable so downstream generators stay keyed.
- Phase 3: TRAVEL_BUDGET_MINUTES is null, currentTravelCap() is always Infinity, copied heat ceiling follows the slowest visible cell, i18n no longer interpolates {budget}, error.noCommonArea has no minute claim across FALLBACK and 15 catalogues, check-i18n guards the two unbounded keys, diagnostics exports travelBudgetUnbounded, and README/DESIGN/process describe the uncapped model.
- Phase 4: config.js re-exports named constants from the JSON (with Infinity sentinel decoding); store, model, util, routing, map, ui, app, state, data, search and diagnostics now import the shared values. tests/source-modules.js was extended to stub the JSON import for Node policy tests.
- Phase 5: regenerated network.json (2,929 lines, 725,634 walk edges, 16.95 MB), hkbus.json/hkbus-meta.json and route-fares.json in lockstep. 179 estimated-trip records and 64 isolated piers are flagged in build-report.json; droppedEdges/skippedTrips/unresolvableStops are 0. SW cache v89 and build-report.json added to ASSETS and the finalize whitelist.
- Phase 6: new no-drop provenance test, ferry-only Allway Gardens to Cheung Chau test asserting 7005 and uncapped 7000009 headway, CI checks on build-report, and an updated interchange fixture (Tsuen Wan/Tai Wai) for the headway tests. npm run lint, graph_sanity.py (ISSUE_COUNT 0), check-data-consistency.py and CI=true npm test (217/217) all passed.
- Phase 7: staging intended tracked files plus new config/ and script/ files; untracked QA artefacts left untouched. Implementation and log committed separately and pushed; no GH Actions watch per user instruction.
## 2026-11-27T07:20Z — Swarm round 2: no new defects; 3 live ones survive v88; five total issues catalogued
- Drift again: live build moved from doc ETag W/"47148fd14cb8f585c2f0fd127db2d53e" / SW zg852-v87 / app.js W/"2ca94d4..." to doc ETag W/"aaab312352fb6dd42cfa64413bbc3516" / SW zg852-v88 / app.js W/"a916917...". All 3 live findings re-verified against v88 and unchanged.
- Survives v88: (1) share-link free-point arrival: pre detail "Pinned point", banner flex, 2 markers; post detail "Anderson Road", banner none, 2 markers, clearPoint unreachable via hidden #pointBanner ancestor. (2) lightRail toggle resets selected result index 3 -> 0 with byte-identical result rows. (3) Beta toggle resets selected result index 3 -> 0 with byte-identical result rows.
- Ruled out by swarm round 2: triple-click Search, start edit/locale switch/add/remove during in-flight search, mobile tab race, cap re-enable after removal/Undo, undo of a point-share overwrite (correctly restores local scenario and clears markers), ambiguous-place Enter/blur, long-name overflow, geocoder label persistence after locale switch. (Earlier two issues remain fixed: cleared-start on v86, library filter on v87.)
- TOTAL distinct genuine issues found this engagement = 5: cleared-start (fixed v86), library filter (fixed v87), share-point arrival (live), mode-toggle selection reset (live), Beta-toggle selection reset (live). The last two likely share one recompute/selection root cause but have different triggers.
- No fixes implemented; no source files changed.
## 2026-11-27T12:48Z — Accepted the seven-phase no-drop, no-cap graph plan
- User supplied the final D1-D6 decisions and a seven-phase plan: canonical config/constants.json with enforced no-magic-numbers, a no-drop build_graph.py with ~722k radius-bounded walk edges and uncapped headways plus build-report.json, an unbounded travel budget, full constants migration, regenerated data in lockstep, new/changed tests, and a separate implementation/observations commit push. Explicitly asked to stop watching the GitHub Actions run.
- Launched three parallel explore agents to inventory the builder and data checks, runtime constants, and tests/deploy alignment before editing. No source files changed in this round yet; the worktree is clean apart from pre-existing untracked QA artefacts.
## 2026-11-27T12:43Z — Full-app loading overlay replaces inline "still loading" errors
- Added a full-screen overlay (#loadingOverlay) with a spinner, staged localized copy (Loading stop/district/fare/language/timetable data…, Polishing up…) and a failure state with a Retry button. app.js drives the stages through new ui.js helpers showLoading/failLoading/hideLoading; body carries aria-busy while loading. Fatal data failures now stay in the overlay instead of an inline alert; a non-fatal map failure stays inline because search still works.
- Retired error.loading from FALLBACK and all 15 catalogues; added nine loading.* keys plus map.searchFirst for the pre-Search map tap, which now shows a map notice instead of claiming the timetable is still loading. SW cache v87 to v88.
- Tests: delayed-network gating regression asserts the overlay, timetable stage, aria-busy and clean teardown; blocked nodes.json now asserts the failure overlay and retry; the pre-Search tap test asserts the honest search-first notice. npm run lint clean; CI=true npm test passed 215/215. Not yet committed or deployed.
## 2026-11-27T07:05Z — Playwright swarm found 3 new live defects on v87
- Build stable during swarm: doc ETag W/"47148fd14cb8f585c2f0fd127db2d53e", sw.js CACHE zg852-v87, installed key zg852-v87.
- Finding A (rank 1, severity 4): share-link round-trip of a map-selected free point is inconsistent. Pre: detail "Pinned point", #pointBanner display:flex, 2 point markers. Post in fresh context: detail "Anderson Road", #pointBanner display:none, still 2 markers, and #clearPoint is effectively invisible because its parent #pointBanner is display:none — the restored point cannot be cleared through the UI. Share state decodes selected {kind:"point",node:394,lat,lon}. Reproduced 4 times.
- Finding B (severity 5): toggling Beta silently resets the selected result (or free point) to result index 0 even though the 7 results are unchanged. Selected "Mong Kok · Exit D3" -> "Hong Kong Palace Museum"; point banner flex -> none, title "Pinned point" -> "Hong Kong Palace Museum". Reproduced 4 times including twice in a dedicated pair.
- Finding C (severity 5): enabling lightRail silently resets the selected result to index 0 although the 7 result rows are byte-identical before and after. "Mong Kok · Exit D3" -> "Hong Kong Palace Museum". Reproduced twice. Likely same root cause as B (recompute clears/reassigns selection); reported separately because the triggers differ.
- Swarm also ruled out: invalid-place errors, 3-person removal/fare reconciliation, mobile tab flow, 320px overflow, XSS escaping, saved-people delete-all, pin-start share, headway recompute, persistence, locale/share-locale, dialog links, recenter, cosmetic toggles. No screenshots of new defects beyond /tmp/opencode/qa/swarm-*.png.
- No fixes implemented; no source files changed.
## 2026-11-27T06:50Z — Final re-check: both previously reported findings now fixed on v87
- Second drift in this session: doc ETag stayed W/"47148fd14cb8f585c2f0fd127db2d53e" but live sw.js moved zg852-v86 -> zg852-v87 and app.js ETag changed W/"aeadcbf..." -> W/"2ca94d4de90195df9196a054aa60c2d4" (css unchanged). Installed key zg852-v87 agrees. This is exactly the case the identity rule warns about: document ETag alone is not a build identity.
- Cleared-start finding: already withdrawn on v86; re-confirmed fixed on v87 (rows=0, #error "Choose a start place for every person.", people face visible).
- Library filter/false-empty finding: NOW FIXED on v87. Three fresh isolated contexts, both close paths: filtered dialog says "No saved people match this search. Clear the search to see everyone." while 2 profiles remain in storage; reopening resets #directorySearch to "" and shows both rows. No page errors.
- Sanity on v87: default search still returns 7 reconciled results ("Hong Kong Palace Museum", spread 1 / longest 18), no console errors.
- CONFirmed findings against final build: ZERO. Nothing survives to fix. No source files changed.
## 2026-11-27T12:06Z — Library filter fix shipped live
- Pushed the filter fix and its log as 9117c7f / eeecc48; CI 45995308336 passed test and deploy. Live zg852.pages.dev now serves sw.js CACHE zg852-v87 with en.json people.libraryNoMatches "No saved people match this search. Clear the search to see everyone." and the unchanged people.libraryEmpty for a genuinely empty library. main...origin/main is 0 0.
## 2026-11-27T06:42Z — Deployment drift to v86: cleared-start finding withdrawn, library finding survives
- IMPORTANT rollout: the live build changed mid-session from doc ETag W/"0ac87b72f298dfaa7adcec69b6f65cac" / SW zg852-v82 / app.js W/"aa9efe..." / app.css W/"ebf778..." to doc ETag W/"47148fd14cb8f585c2f0fd127db2d53e" / SW zg852-v86 / app.js W/"aeadcb..." / app.css W/"027091...". Installed key zg852-v86 agrees with live sw.js. All findings re-verified against v86 only.
- WITHDRAWN: the cleared-start state desync is FIXED in v86. Two fresh contexts: empty #start-p1 + Search gives rows=0, #error "Choose a start place for every person." (display:block), no stale search from Tsuen Wan. Do not report it against the final build.
- SURVIVES v86 (confirmed twice in fresh contexts): Saved-people library filter persists across Escape/Close and shows the false empty state "No saved people yet. Save someone from a card." while localStorage hkfair.v2.directory still holds 2 profiles; clearing the filter restores both rows.
- No further confirmed findings after extensive probing; ruled out: 8-person share roundtrip (unstarted people intentionally dropped), stacked Undo (single-level by design), saved-person Edit silently overwriting the board (documented non-finding), duplicate saves, locale switching with live results, beta toggle sync across desktop/tablet/mobile, dialog focus trap and focus return, keyboard result rows and heat cells, no-JS fallback, fare/interest controls, ranking order (diagnostics scores ascend with displayed order), mobile route-card scroller and fare note.
- v86 regression sweep clean: 7 default results with reconciled fares/times, no console errors or failed requests, mobile results/card fine, share arrival restores scenario+selection.
- Next most important bug to fix: the surviving library filter/false-empty-state defect. No fixes implemented; no source files changed.
## 2026-11-27T12:01Z — Saved-people filter no longer lies about an empty library
- Fixed the confirmed severity-5 library finding at source. renderDirectoryList() now distinguishes a genuinely empty saved-people list (people.libraryEmpty) from a filter with no matches (new people.libraryNoMatches: "No saved people match this search. Clear the search to see everyone."); openDirectory() clears #directorySearch on every open, so neither Escape nor #libraryClose carries a stale query into the next dialog session.
- Added the new key to FALLBACK and all 15 catalogues in one pass; i18n check passed with 198 keys per catalogue and 201 fallback keys. Bumped SW cache v86 to v87.
- Regression in tests/ui-fixes.spec.js filters to a non-matching query, asserts the new no-match copy (and not the false empty copy), then closes via Escape and via #libraryClose and checks the reopened field is blank with all two rows restored. npm run lint clean; CI=true npm test passed 214/214.
## 2026-11-27T11:22Z — Merged, shipped and verified live
- Integrated origin/main's two commits (displayed-fare heat scale, updated legend refresh, data-consistency checks) into the three-fix round. Kept that displayed-fare ceiling and added the logarithmic mapping on top; resolved the engine drawCloud/legend refresh, SW cache and fare-heat test conflicts. SW cache is now v86 (past origin/main's v85).
- npm run lint clean; CI=true npm test passed 213/213 against built public/ with no flakes. Merged and pushed main (63b04f6); CI run 45989392100 passed test and deploy.
- Live verification after deploy: zg852.pages.dev serves sw.js CACHE zg852-v86, en.json error.pointOutOfReach "That point cannot be reached by everyone.", map.pickAnywhere "Journeys have no time limit in this mode.", and app.css #map cursor:pointer. The stale 90-minute rejection is gone from production.
## 2026-11-27T05:13Z — Fixed the genuine defects from the forensic inventory
- Work was isolated in a new worktree because the original session had uncommitted i18n/test edits in the main worktree; HEAD stayed at 6a3b846 and no concurrent file was touched.
- Triage first: of 33 forensic findings, left documented design alone (tolerance sentinel, null padding, full-width slash flag, data-width channel, capture-phase veto, dataset.net, !important storm, seven-copy tooltip, git churn, prepend-only log) and fixed only defects where shipped data, behaviour, or a test contradicted its own claim.
- Fare provenance: regenerated per-row markers from the committed .mdb snapshots with the generator's own choose_fare logic (access_parser installed in a throwaway venv; raw files copied in but gitignored). Full regeneration fails on 104 unmatched routes, so the surgical result was two rows (1760, 1761) changing to td-full-fare-tiebreak and the self-confessing `note` being removed — no fare value changed. Strengthened tests/fares.spec.js to require the generator's source vocabulary and a real tie-break row; added the same domain check plus stale-note rejection to scripts/check-data-consistency.py.
- Fare heat: fareHeatMax() now scales to maxFare of the cells actually painted (<=600) instead of the whole MTR table, where the HK$120 Airport Express fare flattened all ordinary HK$4-16 fares into one swatch. Removed the dead store.fareHeatMax cache and its reset, added updateSettingsLabels() after every search so the legend text follows the scale, and rewrote the fixed-findings browser test to use ordinary Kowloon Bay/Chai Wan origins with a derived displayed top. Added a pure Node regression in fares.spec.js.
- Test integrity: replaced the "fairest|best balance" regex exorcism with compareAreaRank/areaRank assertions; replaced absent-key and stale-phrase exorcisms in truth.spec.js with a rating-invariance assertion and a DOM-derived key-set equality check instead of a magic >100 count.
- Comment truth: corrected four stale claims in build_hkbus_urls.py (distinct fallback reasons are already shipped), reframed hkbus-meta.json in data.js as a build-only artefact the app never reads, and made check-i18n.mjs describe the value/dead-key/untranslated checks it actually runs.
- Deployment: bumped static/sw.js cache v83→v85 (route-fares.json and app.js are precached) and synced AUDIT-REPORT.md.
- Verification: npm run lint green; check-data-consistency.py and graph_sanity.py green; 65 affected tests green after fixing a parallel-run readiness race in the rewritten heat test fixture (wait for data-net=ready before the hash navigation); full suite 207 passed against built public/ on an isolated port 8876 because 8765 was occupied by another session.
## 2026-11-27T05:53Z — Reran full evidence-only black-box QA on live https://zg852.pages.dev after instruction update
- Deployment had rolled forward since the previous session: start AND end identity both doc ETag W/"0ac87b72f298dfaa7adcec69b6f65cac", live sw.js CACHE='zg852-v82', app.js ETag W/"aa9efeab2d89d5e947a1a294f2ea5481", app.css ETag W/"ebf77818d1479fcad1f43c6dda5dd7d6", installed key zg852-v82 with 40 precached assets. No mid-session drift; all observations below are v82.
- Re-ran every subsystem from fresh isolated contexts: default/fare-mode/Central→Kowloon Tong searches (21 routes), 15-locale sweep + Urdu-with-results, mobile 390x844 route-card scroll and 320x568 fit, UI feedback (cap/remove+Undo/last-mode/save/beta), library save/two-click-delete, pin set+replace, share arrival+Undo+reload, legal focus/Escape, locale persistence, offline SW fetch, network hosts, no-fit state.
- Result: ZERO confirmed findings. All leg minutes reconcile to displayed totals; fare markers now follow the updated rule (≈ only for distance-band estimate, snapshot fares exact regardless of mode) with an explicit in-app note; all row fares/spreads match detail; no raw i18n keys, overflow, console/page errors, or unexpected network hosts.
- Notes only: the disabled 8-person cap keeps opacity near 1 mid-transition but has disabled state, not-allowed cursor and explanatory title/aria-label; app.js fetched successfully from SW cache while offline; top-level offline reload remains a documented Playwright artifact; mobile fare note text is longer in v82 (99px) but fully reachable inside the bounded #flipStage scroller.
- No code, tests or configuration changed.

## 2026-11-27T11:12Z — Cleared-start desync, retired budget copy and click cursor
- Confirmed live still serves SW v82 with the old 90-minute strings (verified via curl on zg852.pages.dev); the previous round's source fixes were never committed or deployed, which is why the user still sees "That point cannot be reached by everyone within 90 minutes." Local main is also two commits behind origin/main, so shipping must integrate those commits first.
- Foundation fix for the cleared start: ui.js now enforces that a blank .start-input and a committed origin cannot coexist. A new shared clearCommittedOrigin() drops person.origin, cancels suggestion searches, clears the typed error, persists with save() and calls scheduleRecompute(); resolveTypedOrigin() and the input listener both use it. Search therefore reports the existing visible "Choose a start place for every person." error instead of silently reusing the erased place, and share links carry the cleared origin.
- Cursor: #map now uses cursor:pointer (beats Leaflet .leaflet-grab, including while dragging); pinning keeps crosshair via #map.pinning. No grabby hand on the map surface.
- Added guards: ui-fixes regression asserting a cleared field yields the missing-origin error, no results/heat cells and origin:null in storage; audit-css cursor regression; contradiction-fixes guard that no catalogue can reintroduce a minute-based pin rejection. Lint clean and all three targeted tests pass.
## 2026-11-27T06:28Z — Deeper pass found a second live defect: library filter state/false empty state
- Build still unchanged: doc ETag W/"0ac87b72f298dfaa7adcec69b6f65cac", live sw.js CACHE zg852-v82, installed key zg852-v82.
- Confirmed 2nd finding (severity 5): typing a non-matching query into #directorySearch in the Saved people dialog shows the false empty state "No saved people yet. Save someone from a card." while hkfair.v2.directory still holds two profiles; clearing the query restores both rows. Also, the query persists across closing and reopening the dialog via both Escape and #libraryClose, so a user reopens to an apparently empty library. Reproduced in four fresh isolated contexts (desktop 1440x900, en). Screenshot /tmp/opencode/qa/library-filter-false-empty.png.
- Historical note (T01:09Z, line 695) explicitly listed "library search filters persist across reopening" as a confirmed issue; no later block accepts it, and live behaviour contradicts any fix.
- Newly ruled out: late Photon responses do not reopen dismissed suggestions; start/mode edits after search recompute automatically; keyboard Enter on the roving-tabindex heat cell selects a route; bus-route links and saved-person Add work; a half-confirmed Delete resets on dialog close; navigation to an invalid share hash is cleared with an error; locale switch preserves an in-progress query and focus; renaming a person updates result rows.
- No fixes implemented; no source files changed.
## 2026-11-27T11:05Z — 45-flow user-journey matrix against live production (fork)
- Build identity re-captured at start and three times at end (11:04:40Z, 11:04:56Z): doc ETag W/"0ac87b72f298dfaa7adcec69b6f65cac", live sw.js CACHE zg852-v82, installed key zg852-v82, app.js W/"aa9efeab2d89d5e947a1a294f2ea5481", app.css W/"ebf77818d1479fcad1f43c6dda5dd7d6", precache 40. No drift in the deployed build. The concurrent 11:02Z block records local source work bumping SW to v84, but that is not deployed; every flow below was tested against live v82.
- Tested ~45 distinct user flows in fresh isolated contexts (cleared storage/CacheStorage/SW, waited for [data-net=ready]) with real DOM interactions, twice where a candidate appeared: locale/beta/mode/saved-person/fare-mode/headway/walk-slider/undo persistence across reload; library add/edit/two-click delete; add-cap and configured third-person persistence; suggestion Enter/Escape/invalid text; one-person and 8-person search feedback; rail-only, bus-only, light-rail-only, ferry-only, all-modes-off; same-start, renamed-name propagation; share copy, valid arrival, overwrite+Undo, corrupt hash; mobile Plan/results/Map tabs, heat-cell route card, keyboard-open blur; landscape scroll; all 15 locales and RTL results; legal dialogs; SW offline and diagnostics download.
- Confirmed 1 finding (same behaviour independently logged in the concurrent 06:20Z block, which does not excuse it): clearing Person A's start input to "" and pressing Find fair areas searches with the previous Tsuen Wan origin while the field stays visually empty. Reproduced in two additional fresh contexts in this fork (four total with the 06:20Z pass). Evidence: input value "" with placeholder "Address, place, station or stop"; localStorage people[0].origin.label "Tsuen Wan" before and after blur; 7 results; #error and #actionStatus empty; detail step "Tsuen Wan Station → Hong Kong Palace Museum 14 min"; clipboard share payload people[0].origin.label "Tsuen Wan". Screenshot /tmp/opencode/qa/flow-cleared-start-desync.png.
- All other flows correct: light-rail-only zero results shows visible #error "Your starts reach the network, but no area is reachable by everyone within 90 minutes."; one-person search shows "Add at least two people with a start place." (desktop #error block, mobile visible banner); 8-person missing-start search shows "Choose a start place for every person."; rename propagates to result rows; remove+Undo survives reload; an unconfigured added person is dropped on reload but a configured one persists; corrupt share hash shows "This share link is invalid."; Fare mode/headway/walk/mode/beta/locale all persist. No console errors or failed requests on clean loads.

## 2026-11-27T11:02Z — Unlimited mode has no travel cap; heat scale is logarithmic
- Implemented both requested changes at source. engine.currentTravelCap() returns Infinity in Unlimited mode and feeds the solve key, sourcesFor(), solve() and buildCells(), so switching modes invalidates cached solutions and journeys can run as long as the reachable network allows. selectPoint() dropped both TRAVEL_BUDGET_MINUTES checks; only per-person final-walk tolerance and genuine reachability can now reject a pin.
- Heat colours use a shared heatRatio() log1p mapping in model.js. Bounded time scale still tops out at TRAVEL_BUDGET_MINUTES; Unlimited scales to the slowest visible cell so the whole six-swatch palette is used with no cap; Fare scales to the fare snapshot max. drawCloud() resolves the ceiling once per render.
- Copy/i18n: map.pickAnywhere and error.pointOutOfReach no longer quote a budget — the Unlimited hint promises no time limit and still discloses the final-walk rejection. Updated FALLBACK, all 15 catalogues, the no-JS literal, and narrowed check-i18n.mjs BUDGET_KEYS to error.noCommonArea. Bumped SW cache zg852-v83 to zg852-v84.
- Docs: README.md, DESIGN.md (new authoritative bullets and corrected history) and process.html now describe the uncapped Unlimited mode and the logarithmic heat mapping.
- Tests: added pure regressions for heatRatio and an Infinity-cap buildCells case, a browser check that bounded and Unlimited maps use more than two heat swatches, and updated Unlimited-hint, catalogue-parity and out-of-reach-pin expectations; the fare heat test now asserts the shared log mapping. npm run lint clean; CI=true npm test ran 209 tests with only two parallel-load flakes (both passed on retry and again in isolation).
## 2026-11-27T06:20Z — Deeper black-box pass: one confirmed cleared-start state desync
- Build unchanged throughout: doc ETag W/"0ac87b72f298dfaa7adcec69b6f65cac", live sw.js CACHE zg852-v82, installed key zg852-v82, js/css ETags identical to the 06:09Z pass.
- Confirmed 1 finding: clearing Person A's start input to an empty string and pressing Find fair areas runs the search with the previous Tsuen Wan origin while the field stays visually empty. Reproduced in four fresh isolated contexts (desktop 1440x900). Evidence: input value "" with placeholder "Address, place, station or stop"; 7 results; #error and #actionStatus empty; detail step "Tsuen Wan Station → Hong Kong Palace Museum"; clipboard share state people[0].origin.node 12912 label "Tsuen Wan". Typing free text (e.g. "Mong Kok") DOES commit, so the bug is specific to the empty-clear path. Screenshot /tmp/opencode/qa/empty-start-desync.png.
- Hard re-verification also resolved: one-person search is NOT silent (desktop #error "Add at least two people with a start place." and mobile has a visible bottom banner plus a No fair areas yet panel); removing a person with results shown flips to the people face, so the stale detail DOM is hidden and not user-visible; heat legend's six swatches are an intentional absolute scale per prior source review (observations T01:07Z); leg minutes/fares/spreads reconcile across all 7 default results and a rail-only interchange scenario; renaming updates result names; locale switch keeps query and focus; invalid share hashes are cleared with an error; suggestion aria-activedescendant and aria-selected update on ArrowDown; Unlimited heat cells are aria-hidden/non-interactive and map taps select a reachable point; diagnostics download matches the clipboard JSON.
- No fixes implemented; no source files changed.
## 2026-11-27T10:54Z — Fresh evidence-only black-box QA/polish pass (fork) against live production
- Build identity captured START and END via cache-busted no-store fetch from a live page: doc ETag W/"0ac87b72f298dfaa7adcec69b6f65cac"; live sw.js CACHE zg852-v82; installed cache key zg852-v82 (agrees with live); precache 40 after SW settle (0 before settle); app.js ETag W/"aa9efeab2d89d5e947a1a294f2ea5481"; app.css ETag W/"ebf77818d1479fcad1f43c6dda5dd7d6". Identical at both ends — no mid-session drift, so every observation is against the final build.
- Fresh isolated contexts; localStorage/sessionStorage/IndexedDB/CacheStorage/SW cleared before first pass; desktop 1440x900, mobile 375x812, landscape 812x375; all 15 locales. Zero console errors, zero failed requests on clean loads.
- Result: ZERO confirmed findings. Every candidate re-verified in fresh contexts and resolved as an artifact or documented behaviour: ja showing zh-Hans text was a 450 ms locale-switch wait artifact (1500 ms shows correct Japanese, reproducible en→ja→en→ja); share-link arrival with detail face none/empty status was an early capture (longer wait shows detail display block, selected result restored; status only appears on overwrite of a local scenario); body.keyboard-open hides #go/tabbar while an input is focused and restores both on blur; mobile map route card #flipStage is hidden until a heat cell is tapped in Map view (selecting a result in Fair areas then switching tabs does not open it); a hidden #name-p1 in one feedback run was a Playwright click/scroll artifact (DOM-state add flow keeps name inputs visible through the 8-person cap); clipboard readText failure in a secondary context was a missing permission grant.
- Verified: 7-result search with detail leg reconciliation (PA 2+20+2=24, PB 2+9+7+4+2+2=26, spread 2, single aggregate fare HK$13.2, interchange note in second ride leg .leg-meta); ≈ markers only on distance-band estimated fares; full-name exposure via .person-name title with ellipsis; library add/edit/two-click delete; mode rejection, save/remove+Undo, cap disabled with tooltip, beta + diagnostics download; share overwrite announcement with working Undo; RTL results with no overflow; all 15 catalogues switch with no raw keys; legal dialogs localized summary/note with Escape focus return; SW offline serves /app.js, /app.css and /index.html; landscape chips reachable via scrollable .layout.
- Screenshots: /tmp/opencode/qa/{discover-desktop-en,fares-detail-en,mobile-375-initial,mobile-375-results,mobile-375-map-card-final,mobile-map-after-cell-tap,legal-en,legal-ur,urdu-results-final,nofit-en,share-arrival-deep}.png. No repository files changed; no fixes implemented.

## 2026-11-27T06:09Z — Fresh black-box QA/polish pass against live production
- Build identity captured at START and END via cache-busted no-store fetch from live page: doc ETag W/"0ac87b72f298dfaa7adcec69b6f65cac"; live sw.js CACHE zg852-v82; installed cache key zg852-v82 (agrees with live sw.js); app.js ETag W/"aa9efeab2d89d5e947a1a294f2ea5481"; app.css ETag W/"ebf77818d1479fcad1f43c6dda5dd7d6". No drift during the session. Precache count 39 on plain load vs 40 after forced clear (hkbus.json runtime-added entry), benign.
- Fresh isolated contexts; storage/Cache Storage/SW cleared before first pass; desktop 1440x900, mobile 375x812, landscape 812x375; all 15 locales. Clean load: zero console errors, zero failed requests.
- Result: ZERO confirmed findings. Every candidate re-verified in a fresh context and resolved as a test artifact or documented behaviour: apparent locale one-step lag was a 250 ms wait artifact (all 15 apply, ur dir=rtl, no raw keys/placeholders); collapsed mobile card width 0 is the CSS flip transform and the fare note is reachable after expanding #toggleRoute and scrolling #flipStage; share-link announcement/Undo appears only when an edited local scenario is overwritten (verified explicitly); legal dialogs are native <dialog id=legalDialog> with localized .legal-summary/.legal-note and Escape focus return; chips and headway at 812x375 are reachable via the scrollable .layout (scrollHeight 1266 / clientHeight 207); long names are exposed via .person-name title attributes; net::ERR_ABORTED on data/hkbus.json occurs only during forced cache-clearing reloads.
- Also verified: 7 default routes with leg minutes reconciling to totals and correct ≈ placement; rail-only scenario with interchange wait included in the displayed total; Fare mode and Unlimited tolerance; suggestion keyboard/Enter, add cap, save/remove+Undo, library two-click delete, beta toggling and diagnostics download; RTL with results and RTL legal dialog with no overflow; mobile Plan/results/map tabs and route-card scroller.
- Screenshots: /tmp/opencode/qa/{mobile-375-results,mobile-375-expanded-card,legal-en,legal-urdu,urdu-results,share-arrival,mobile-landscape-plan,mobile-landscape-scrolled}.png. No repository files changed; no fixes implemented.

## 2026-11-27T06:05Z — Live QA rerun against final build
- Production ETag changed: main doc W/"0ac87b72f298dfaa7adcec69b6f65cac" (previous W/"aa5d38d69e0bcd49cde65257680751f7"); SW cache zg852-v82 (previous v73); poi-index ETag unchanged W/"80baeca9f4e71a8ccde4937ce91251b0".
- Re-read Process/Privacy/Terms/Credits: fit score now documented, bus/ferry fares are published fares with ≈ only for distance-band fallback, ferry/light-rail modes added. Dropped obsolete findings (fairest-first copy, map-tile error, bus-fare estimate claim).
- Re-verified twice with fresh resets: zero-people deletion, stale mode-guard status, stale removal status, results lost on reload, share URL unchanged, incomplete route key, row times omitted, default names empty, ferry-only no results.
- Localization clean across all 15 locales; mobile flow and map tiles fine on final build.
## 2026-11-27T06:02Z — Clarification requested on "execute poteto"
- User typed "execute poteto" after the refined option 1 plan and my offer to implement phase 1 in a fresh worktree. The instruction is ambiguous (likely a typo for "execute prototype" / "execute plan"), so I asked which scope to implement before changing any code. No code changes made.

## 2026-11-27T05:58Z — HTTP stress test completed; refined option 1 plan finalised
- Stress test measured a real 88,642 B Monaco pedestrian bundle: spec-206 = 3 requests/88,642 B; Pages-style 200-full-body = 3 requests/265,926 B (identical route); 200-with-only-slice also worked; any `Content-Encoding: gzip` on a Range response fails in Chromium (`net::ERR_CONTENT_DECODING_FAILED`) though Node tolerates it. Missing ETag/Content-Range/Content-Type/Accept-Ranges all worked; CORS absence fails cross-origin. Worker boot 23-57 ms, open 3-20 ms, first route 41-193 ms, warm routes no new GETs. Two concurrent routes dedupe; two opens do not.
- Major refinement discovered: there is no no-Range library option, but a custom `fetcher` can GET the whole bundle once, cache the ArrayBuffer in the worker, and serve the three Range-shaped calls from memory — measured 1 GET / 88,642 B with identical route. This makes Cloudflare Pages viable without R2 (no Range header, so Pages' 200 behaviour and auto-gzip are harmless); R2 remains an optional cold-start optimisation.
- Refined plan delivered in chat with exact API usage (`RoadRouter.open(url, fetcher, {profile:'pedestrian',maxDetourFactor:3})`, input {lat,lng}, output [lng,lat], durationSeconds), provenance sidecar, in-place pin patch instead of full recompute, validation-mismatch disclosure, error strings, test strategy and effort estimate. No files changed apart from this log.

## 2026-11-27T05:52Z — Integration study refined option 1's design
- Read-only app study found: (a) changing ONLY the final pin walk minutes in `describe()` (`routing.js:399-409`) affects `shownTotal`/`result.times`/gap and display, but NOT cell ranking, fairness filters, heat colour or fares — ranking happens earlier in `buildCells` and costCache stores fare aggregates only. This removes the earlier "rankings change" concern for a minutes+geometry-only refinement.
- (b) `scheduleRecompute()` clears map output and nulls `pointSelection` (`ui.js:281`, `map.js:144-154`), so a pin is lost; `onSearchSettled` fires before `applySelection`. Better design: patch the selected result in place via `prepareRoutes` + re-render instead of a full recompute, avoiding pin loss and the 500 ms debounce. (c) `describe()` is synchronous, so routed results must be pre-fetched into `store.geoCache` (`store.js:19`). (d) Pin acceptance uses raw straight-line minutes (`map.js:525,533`), so longer routed minutes would create an acceptance/display mismatch unless disclosed. (e) `static/preview-config.js` verbatim global pattern is the clean opt-in for a bundle URL; no new settings UI. (f) New disclosure keys need FALLBACK + 15 catalogues + `src/index.html` no-JS fallback equal to en.json + process.html:38. (g) Tests extend `audit-state.spec.js`, `e2e.spec.js`, `map-fixes.spec.js`, `truth.spec.js`; worker fault injection needs fresh-context `context.route` (ui-fixes.spec.js:100-124) and some specs block service workers.
- Source audit and HTTP stress-test agents still running; final refined plan pending their measurements.

## 2026-11-27T05:47Z — Fleshed out option 1 as a complete implementation plan
- User asked for option 1 (roadgraph-router-v2) to be fully specified after the cleanup. Delivered a chat-only plan covering: build pipeline (`roadgraph-compile` pedestrian profile, HK PBF, 10.75 MB bundle, provenance manifest), static asset layout, runtime worker/facade/store/engine/map changes, caching/fallback semantics, Pages Range handling (R2 preferred, Pages tolerates with ~3x downloads), SW bypass for /routing/* to avoid poisoning path-only cache, Vite stable worker name, finalize headers/CSP, A/B behavioural tests with context.route, i18n disclosure, phased rollout and risks. No files changed apart from this log; no implementation started.

## 2026-11-27T05:41Z — Cleaned up prototype artifacts; explained options 0 and 1 plainly
- User asked to clean up my changes before narrowing the decision to option 0 or 1. Removed ROUTING-FOSS-REPORT.md, force-removed the three foss-* prototype worktrees (leaving the pre-existing audit-* and fix-real-issues worktrees untouched), and reverted my uncommitted observations.md blocks back to the index. The 04:14Z block is already inside commit 6a3b846 (made during the session) and cannot be removed without rewriting history, so it stays.
- Explained the two remaining options in plain terms: option 0 is a build-time data change (precompute OSM footpath polylines/times for existing stop pairs into network.json; browser just draws stored points, no new runtime component); option 1 is a runtime engine change (compile HK OSM into a compact .efrb, ship it as a static asset, compute arbitrary pin-to-stop walks in a Web Worker with A*, falling back to today's formula). Both leave the transit Dijkstra, fares and fairness ranking untouched.

## 2026-11-27T04:14Z — Researched FOSS browser routers against free static hosting
- Clarified that "no server-side" has two meanings: (a) no backend we operate — already achieved by the current Cloudflare Pages static deployment; (b) zero third-party runtime requests — not current, because Photon place search and OpenFreeMap tiles are external keyless services.
- Researched the actual libraries: `valhalla-wasm` (`valhalla-browser` npm, MIT SDK) runs Valhalla in a Web Worker, supports `pedestrian` costing, and loads standard tiles via HTTP ranges from an indexed TAR or individual `.gph`; tiles are built offline from an OSM PBF with pinned native tools/Docker and can be served statically, but need CORS, byte ranges, correct MIME types, immutable manifests, CSP `blob:`/`wasm-unsafe-eval`, and desktop-only verification. `roadgraph-router-v2` compiles an OSM PBF into a compact `.efrb` bundle with a Node 22 compiler, routes with A* in a Web Worker via HTTP ranges; documented Portugal benchmark: 425 MB PBF → 38 MB bundle, ~4.3 MB downloaded for a city route, 24.5 kB gzipped library, supports pedestrian/bicycle profiles. Its GitHub link currently 404s, so project availability/licence needs verification before adoption; it has no passenger-transit/timetable model. Overpass-based path-finding requires a live third-party server and is unsuitable for HK-wide or a no-server constraint.
- Verified Cloudflare Pages Free limits (docs dated 2026-11-19): 500 builds/month, 20,000 files, 25 MiB per asset, 100 `_headers` rules; larger files should go to an R2 public bucket. Recommendation: keep the client-side solver; fix walking off-line at build time (preferred) or add a lazily loaded pedestrian `.efrb` bundle as a static asset if arbitrary pin-to-stop paths are needed. No tracked files changed apart from this log.

## 2026-11-27T04:25Z — Combined fix push for the re-triaged shortlist
- Re-triaged the 109-item forensic report down to 16 genuine defects and implemented them across four disjoint workstreams; the concurrent 90→150-minute travel-budget change was included in this single commit at the user's explicit direction rather than isolated, because its catalogue/SW/observations edits were interleaved with this push.
- Copy/i18n: README no longer claims Fare mode only reorders or that #goPlan opens route steps; privacy pages inventory all diagnostics export fields and qualify clipboard copy as best-effort; the Unlimited hint now discloses the final-walk rejection. FALLBACK, all 15 catalogues and the no-JS literal updated in one pass; per-catalogue and no-JS parity regressions added.
- Test integrity: removed vacuous headway assertions and made them require a real interchange (Tsuen Wan/Sha Tin rail-only scenario); dotted catalogue keys asserted via literal key containment, not nested toHaveProperty paths; fault-injection tests moved to fresh browser contexts without re-registering shared routes; source-tree fallback oracle switched to built public/index.html; first-party JSON fabrication replaced with a pure source-module ranking test.
- Pipeline: POI CSV fetches now raise for HTTP errors and pagination no longer truncates on an empty page with a known total; Overture is recorded as a local non-retained input instead of a fetched URL in both generator and shipped JSON; MTR CSV parser exported and unit-tested offline; tie-selected route fares get a distinct source marker in future regenerations with a pure helper regression; finalize now checks fares/fareSources key-set equality; new offline scripts/check-data-consistency.py wired into CI; graph.json comments no longer claim a committed baseline.
- Small correctness: SW registration failures log unconditionally, npm prepare no longer rewrites git config (opt-in hooks:install instead), legal canonical/OG URLs aligned with sitemap and llms.txt, DESIGN.md footer/self-contradiction corrected.
- Verification: npm run lint green (15 catalogues / 197 keys / 200 fallback keys / 128 literal keys); focused regressions green after fixing the shared fixture; full npm test 206/206 against rebuilt public/. Untracked QA artefacts and __pycache__ left unstaged.

## 2026-11-27T04:13Z — Cross-checked routing findings from the exploration agent
- The read-only exploration agent confirmed the direct reads: no OSRM/Valhalla/GraphHopper/Google Directions endpoint or key exists anywhere; the only external hosts are Photon (`search.js:51-69`, place search) and OpenFreeMap vector tiles/glyphs (`map.js:25-52`, basemap). No Overpass usage, no Leaflet routing plugin; routes are plain `L.polyline` at `map.js:468`.
- Extra detail: recompute callers are `ui.js:252,333,441,606,693,746`; Search button `app.js:153`; shared-URL auto-run `app.js:58-88`; `TRAVEL_BUDGET_MINUTES=150`. Walk legs are free and never estimated (`routing.js:69-74`); `≈` appears only when a published fare is missing (`fares.js:37-39`).
- Routing tests derive expectations from bundled JSON/exported policy rather than hard-coded speeds or band amounts (fares.spec.js, calc-logic-fixes.spec.js, live-findings-fixes.spec.js, truth.spec.js, e2e.spec.js); `real-network.spec.js` is the only live-host suite. This reinforces the recommendation to fix walking at build time and keep the client-side solver, with behavioural regressions rather than fixture shortcuts.

## 2026-11-27T04:11Z — Answered how routing works and assessed FOSS alternatives
- Explored the current route planner: it is not backed by any external routing API or library. `scripts/build_graph.py` compiles a community HK GTFS feed into `static/data/network.json` (5.7 MB) plus `nodes.json`; `src/js/data.js:53-77` loads them and `src/js/routing.js` runs a hand-written multi-source Dijkstra with (node,line) states, mode-bit ride filtering, boarding penalties and optional headway. `engine.js:22-140` turns reachable nodes into 0.005-degree fair cells; `engine.js:141-166` triggers recompute; README.md:26 explicitly says the engine stays hand-written for a no-backend static site.
- Walking is synthetic, not street-network based: `build_graph.py:44-49,119-120,463-517` makes walk links only between stops within 400 m (max 6 neighbours) plus platform/exit/interchange links, with time = haversine / 4.5 km/h × 1.3 detour; `util.js:14-24` uses the same model for origin access with a 1-minute buffer; `routing.js:399-408` draws the final pin walk as a straight chord; `map.js:464-468` draws dotted straight polylines. `routing.js:415-420` deliberately prefers a direct walk whenever it fits the person's tolerance (default 20 min) even if transit is faster, which explains most "strange walking routes".
- Evaluated the user's FOSS options: valhalla-wasm and roadgraph-router solve street-network point-to-point routing, which this app does not do; geojson-path-finder/Overpass is too small-scale and adds a runtime network dependency. Recommended the pragmatic fit: compute pedestrian paths off-line at build time (OSM + osmnx/networkx or an OSRM/Valhalla foot profile in CI), store real walk distances and polylines in network.json, and keep the existing client-side transit solver; reserve runtime WASM routing only for true arbitrary-pin door-to-door paths. No implementation was requested or performed; no tracked files were changed apart from this log.

## 2026-11-27T03:51Z — Fix push for the six surviving genuine findings
- Re-scoped the 169-item forensic inventory down to six real defects after rejecting style/test-hygiene padding and two false positives: the Light Rail off-by-one and "every place gets a time" claims were checked against describe()/bestTimes() and were not bugs. Nothing else from the inventory was changed.
- Light-rail-only mode: `MODE_NODE_KINDS.lightRail` now includes kind 4, so the 362 real light-rail stops in network.json are valid origins; ride-edge filtering still comes from modesMask in solve(). Regression in tests/calc-logic-fixes.spec.js.
- Bus links: `score_route_match()` no longer returns `candidates[0]` without evidence and now requires a 0.5 endpoint score. hkbus.json/hkbus-meta.json regenerated and aligned with all 2,899 network lines (2,730 deep links, 92 generic searches, 77 null). Snapshot regression in tests/fixed-findings.spec.js.
- Vector preferences: every normalised vector object carries `v`, so a deliberate all-ones beta preference survives a reload instead of matching the legacy reset. Regression in tests/calc-logic-fixes.spec.js.
- Copy: bus/ferry figures are disclosed as published full-route adult fares rather than segment fares; headway copy describes the frequency-band-weighted service-day average and its default; the recenter legend discloses that undrawn listed routes are included. FALLBACK, all 15 catalogues and no-JS fallbacks updated; three regressions in tests/contradiction-fixes.spec.js.
- SW cache bumped v81→v82 and AUDIT-REPORT.md "Current status" synced. Verification: focused regressions 6/6, npm run lint green, full npm test 202/202 against built public/. Untracked QA artefacts and scripts/__pycache__ left unstaged.

## 2026-11-27T03:34Z — Fix push for the 44-item bullshit-detector inventory
- Re-read the current worktree as evidence, froze HEAD at 807b936, and fixed the actionable set from the 44-item forensic report with three disjoint parallel workstreams (copy/i18n/docs, tests/gates, pipeline/SW). Deliberate (a) encodings and governance (sentinel tolerance, negative graph states, stringly keys, WeakMaps, CSS/data channels, z-index ladder, prepend-only log) were left as documented design, consistent with prior rounds.
- User-facing honesty: README tie-break order corrected to longest-then-spread; `results.header` no longer claims "best balance first"; `results.fareNote`, `map.pickAnywhere`, `map.routeKeyHelp`, `legal.summaryProcess` and `options.interestsHelp` now match their implementations (weighted-free-point, ferry/light-rail styling, hidden fit score, published-fare limitation, per-row POI proxies). FALLBACK + all 15 catalogues + no-JS fallbacks updated in one pass; DESIGN.md's stale supersession marker and the hkbus/data i18n comments corrected.
- Pipeline honesty: the equal-score max-fare tie-break and the hyphen-truncated slug split are now explicit disclosures in `generate-route-fares.py` and Process copy (numbers unchanged); `build_hkbus_urls.py` emits distinct fallback reasons; the SW cache bumped v80→v81 with the silent cache-write catch replaced by a logged warning.
- Tests/gates: the "fairest first" literal exorcism became a real regex against any absolute fairness claim; vacuous absent-key assertions removed; no-JS carve-out justified per key; hardcoded top-7 replaced with shared `RESULTS_LIMIT`; check-i18n gained the reverse FALLBACK→en key check; RAW_KEY covers `diag|nav`; Process tie-break/proxy disclosures got a behavioural regression; the parallel-load slider race in audit-map was fixed at the fixture by waiting for `aria-valuetext=Unlimited` (assertions unchanged).
- Verification: `npm run lint` green (15 catalogues / 197 keys / 200 fallback keys / 128 literal keys); full `npm test` 196/196 against rebuilt `public/` (first run 195/196, one flaky pre-Search tap race fixed at setup then green). Untracked QA artefacts left untouched; implementation and this log are committed separately.
- Deferred with reasons: git history and the prepend-only log cannot be rewritten; shipped `hkbus-meta.json` gains distinct reasons on next regeneration (not deployed); route-fares snapshot not regenerated (disclosure chosen over untestable data churn); sentinel encodings, DOM/CSS channels, swallowed low-level catches and fixed UI timers remain documented design rather than behaviour changes.

## 2026-11-27T03:25Z — Six test/gate honesty fixes scoped to owned files
- Replaced the contradiction-fixes "fairest first" literal exorcism with a regex that rejects any absolute fairness-ranking claim (`fairest|best balance`) in `results.header`, and renamed the test accordingly.
- Removed the vacuous "deliberately absent keys" loop from the e2e catalogue test and narrowed its name to what it checks: shared en.json keys plus served-English spot checks.
- Renamed the truth.spec no-JS fallback parity test to disclose its two documented shorter labels and recorded a per-key justification (`legal.title` short nav aria-label, `diag.help` short export tooltip) without weakening the byte-for-byte loop.
- Added `RESULTS_LIMIT=7` to src/js/config.js, used it at both engine.js `slice(0,7)` sites, and derived the mobile cap assertion from that constant via `loadSourceModule('config.js')` instead of a manual literal.
- Extended scripts/check-i18n.mjs with the reverse FALLBACK→en key check (allowing only the three reviewed plural bases) and corrected the success line to say FALLBACK values match en.json for shared keys.
- Added `diag` and `nav` to the production-smoke RAW_KEY allowlist and renamed that test to disclose its best-effort scanned-text scope.
- Verification: `npm run lint` green (which also runs `npm run i18n:check`: 15 catalogues / 197 keys / 200 fallback keys / 128 literal keys, FALLBACK values match for shared keys). No commit made; untracked QA artefacts untouched.

## 2026-11-27T03:01Z — Three prompt additions for future forensic QA rounds
- User asked for three sentences to add to the read-only hunter prompt; no prompt file exists in the repo or OpenCode config, so the additions were delivered in chat.
- Additions target the three real slowdowns: pin and re-verify a git snapshot so a concurrent fix round cannot invalidate evidence mid-read; probe shipped JSON shape and run programmatic cross-file parity before reading source; and force claim/implementation/test triangles with exact file:line snippets plus (a)/(b)/(c) classification.

## 2026-11-27T02:30Z — Fix push for the 197-item forensic inventory
- Re-read the current worktree as evidence and produced a 197-item forensic inventory across nine categories; triaged it into ~31 genuine user-visible defects, ~44 test/gate dishonesty items, ~38 pipeline/deploy integrity issues, ~29 meta/governance items and ~55 documented code smells, then fixed the actionable high-impact set through four disjoint parallel workstreams (core/pipeline, UI/copy/i18n, build/deploy/docs, test honesty).
- Fares/data: fixed the Light Rail stop-count off-by-one (N ride edges mean N+1 chart stops) with a unit regression; made the reviewed-unmatched MTR station set explicit (Airport, AsiaWorld-Expo, Hong Kong); added printed low-score bus-fare and pipeline-skip counters; added a build-time alignment guard tying network.json line count to hkbus.json and route-fares.json keys.
- Copy/i18n: corrected recenter, tap-anywhere and route-key legend claims in FALLBACK + all 15 catalogues + no-JavaScript fallbacks; rewrote Process disclosures (90-minute cap, mode prefilter, 12-source cap, fixed grid, fit-score tie-breaks, shape fallback, no wait note in tooltip); made DESIGN.md's authoritative ranking line truthful; the i18n gate now claims only the reviewed key set it actually checks; added a programmatic no-JS fallback parity regression covering 129 key/fallback pairs.
- Build/CI: bound tested bytes to deployed bytes with a SHA-256 manifest and artifact handoff; added graph_sanity.py to CI; stopped in-flight deploy cancellation; guarded the prepare hook and the observations prepend check; bumped the SW cache v78->v80 after all cached-asset edits; added superseded banners to historical audit docs.
- Tests: replaced bundle-string and source-text oracles with DOM/behavioural assertions, derived catalogue copy from en.json, asserted visible #mobileError alongside #error, made real-network and CI test names honest, and left every existing page.route handler untouched.
- Verification: npm run lint green (15 catalogues / 197 keys / 200 fallback keys / 128 literal keys); focused regressions 7/7; full npm test 196/196 against built public/.
- Deferred with reasons: historical git history and the prepend-only log cannot be rewritten; ranked-on-rounded-minutes, display precision, sentinel encodings, DOM/CSS channels, swallowed catches and fixed UI timers remain documented design rather than behaviour changes; untracked QA artefacts left untouched per AGENTS.md.

## 2026-11-27T01:45Z — Updated the forensic hunt prompt with speed-ups
- User asked for tips that would have made the read-only bullshit-detector audit faster. No prompt file exists in the repo or OpenCode config; the prompt is conversation-native, so the update was delivered in chat as a drop-in FAST AUDIT PLAYBOOK section.
- Tips drawn from what actually slowed this audit: a concurrent fix round mutated 54 tracked files mid-read (freeze/re-verify snapshot), whole-file serial reading of a 1603-line spec, and hand-writing an 83-item report after exhaustive coverage.
- Highest-yield additions: one machine-readable inventory pass; data-shape probes before source reading (zero fares, null padding, category codes, generation timestamps); a confession-regex grep; claim/implementation/test triangles in parallel batches; programmatic FALLBACK-vs-catalogue and HTML-fallback-vs-catalogue value parity; test-pattern grep narrowed to ~40 sites; tag (a)/(b)/(c) at discovery; time-box phases.
- Verified no on-disk prompt file via grep of repo and ~/.config/opencode/skills; no application files changed this round.

## 2026-11-27T01:29Z — Fix-push for residual forensic findings (honest copy, gate parity, tests, pipeline)
- Triaged the 83-item forensic inventory into 21 ASAP defects, 20 scheduled issues, 32 code smells and 10 meta items; fixed the actionable residue left by the previous fix round and left deliberate encodings documented.
- Copy/i18n: synced all six stale no-JS fallbacks in src/index.html to en.json, added `results.walkPreference` to FALLBACK + all 15 catalogues, disclosed the hidden fit score in DESIGN/README/process, disclosed the walk-first preference and 1-minute walk buffer in process.html and the detail face, listed all localStorage keys in PRIVACY.md, corrected the fuzzy bus-link copy in all catalogues, and fixed stale preview-config/noindex comments and the QA skill's 60-minute cap.
- Gate: scripts/check-i18n.mjs now compares FALLBACK values to en.json (not just key sets) and reports that in its success line; 197 keys, 200 fallback keys, value parity green.
- Code: loadNetwork() now publishes one shared promise and only sets NET after adjacency tables exist; triggerSearch uses queueMicrotask instead of a fixed 30 ms; store.selection veto became an explicit setSelection(value,{force}) with restore paths opting in; local .mdb snapshots are SHA-verified on every run; SW cache bumped v77→v78 with AUDIT-REPORT.md updated.
- Tests: truth.spec.js gained no-JS fallback parity and privacy-key coverage regressions plus an honest test name; contradiction-fixes.spec.js gained fit-score/walk-preference/buffer disclosure coverage and an honest recenter name; ui-fixes.spec.js names the simulated Photon outage; fairness.spec.js derives slider positions from helpers.sliderPosition.
- Verification: `npm run lint` green; focused specs 43/43; full `npm test` 194/194 against built public/ (two first-run regressions—premature Search against a half-built graph and a taller mobile collapsed card—were fixed at source, not by weakening assertions). Local ROUTE_*.mdb files all match the SHA manifest. Untracked QA artefacts left untouched.

## 2026-11-27T01:11Z — Residual forensic fix round completed and pushed
- Re-audited current HEAD after 42cf7fc/979dd57 and fixed the residual live findings: truthful copy in FALLBACK + 15 catalogues (results.header no longer 'fairest first', legal.summaryProcess no longer calls all bus fares estimates, fareNote distinguishes MTR Octopus from TD full fares, recenter and route-key legends match the code); AUDIT-REPORT cache v77, DESIGN contradictions, llms four modes, preview-config single-source claim and README prepare-hook disclosure corrected.
- Build/data: preview-config.js tag is now authored in each source HTML page instead of patched into built output by finalize.mjs; cross-station zero MTR fares removed from the snapshot and the generator now skips cross-station zeros while keeping legitimate self-pair zeros; hkbus generator reasons aligned with the shipped generic data; dead MAX_COST_CELLS removed; service-worker cache bumped v76 to v77.
- Code/tests: stale comments and dead CSS channels/keyframes removed; recenter comment now admits starts are inside the fitted paths; service-worker cache/precache assertions now read CacheStorage at runtime instead of regexing source; invented pixel zones and synthetic DOM clicks replaced with real hit-testing and page.mouse.click; copy assertions derived from the English catalogue; 'Finding 1..10' quota labels removed; regressions added for zero fares, fareSources, header/summary copy and built script order.
- Verification: npm run lint green (15 catalogues / 196 keys / 199 fallback keys / 127 literal keys); npm test green with 191/191 against built public/. Implementation committed as 60a46ad; this log block is the separate observations commit.
- Deferred, with reasons: git history and the prepend-only log cannot be rewritten; the directional time asymmetry in network.json needs a full GTFS regeneration plus feed validation (behavioural change, not a copy fix); the raw .mdb/GTFS snapshots stay untracked by repository policy.
## 2026-11-27T01:09Z — Fix verification: two test-fixture repairs
- First full suite run: 189/191 passed. Two failures were fixture/setup problems, not weakened assertions: the CI script test needed to assert script names and their tools instead of literal 'npm run ...' strings absent from package.json; the mobile heat-tap helper returned null because a single centre-point hit test can land on an overlapping cell.
- Replaced the CI oracle with JSON-parsed script declarations and rewrote visibleHeatTarget() to sample real hit-test points inside positive-size on-screen cells (no invented pixel bands). Both targeted tests pass.
- Staged 52 implementation files; observations.md is intentionally excluded from that stage. Full suite rerun is in progress; commit and push follow its result.
## 2026-11-27T01:07Z — Residual forensic-fix round in progress
- Re-audited HEAD after commits 42cf7fc/979dd57 had already fixed most of the 115-item report; identified the residual live items and dispatched four disjoint implementation agents.
- Fixed: truthful copy in FALLBACK + all 15 catalogues (results.header, legal.summaryProcess, results.fareNote, map.recenterKey, map.routeKeyHelp); AUDIT-REPORT/DESIGN/llms/preview-config/README corrections; preview-config tag authored in source instead of patched by finalize; cross-station zero MTR fares removed with a generator guard that keeps legitimate self-pair zeros; hkbus generator reasons aligned with shipped data; dead MAX_COST_CELLS removed; SW cache bumped to v77; stale code comments and dead CSS channels/keyframes removed.
- Tests: replaced source-regex SW oracles with CacheStorage behaviour, removed invented pixel zones and synthetic clicks, derived copy assertions from the English catalogue, removed the Finding 1..10 quota labels, and added focused regressions for zero fares, fareSources, header copy and built-page script order.
- npm run lint is green (15 catalogues / 196 keys / 199 fallback keys / 127 literal keys). Full npm test is running against built public/; commit and push pending its result.
## 2026-11-27 — Full forensic-audit fix round (all 70 findings, refactor-everything scope)
- Triaged every reported finding into actionable lies/bugs versus documented design. Fixed all actionable items and refactored the remaining safe class-(a) encodings; data-format contracts (hkbus.json null slots, fare matrix keys) were retained with honest comments because changing them would rewrite shipped datasets.
- Core logic: shared links now preserve lightRail and ferry (state.js), diagnostics bounded/unbounded flags use isUnboundedTolerance, dead vectorAdjustment ranking plumbing removed, reconstructChain no longer uses a module-global Set, warnedOnce key simplified, and the Dijkstra state codec moved from stride arithmetic to explicit (node,line) keys.
- UI/process: replaced the 900ms mobile handoff with a one-shot onSearchSettled event, removed the 0.5-minute 'already there' epsilon in favour of a leg-structure check, tightened the maplibre teardown shim, and documented WeakMap/CSP/z-index/layout channels honestly; z-notice moved 951→952.
- Copy/i18n: process page and README now tell the truth about TD snapshot bus fares and the fare-mode time filter; no-JS fallbacks, beta-copy-count comment, privacy share disclosure and DESIGN supersession tag corrected; map.vectorKey and options.interestsHelp rewritten honestly in FALLBACK and all 15 catalogues (196 keys each).
- Build/deploy: route-fares.json now ships fareSources for all 2,745 fares; dead hkbus-meta.json precache and markdown doc copy removed; generated graph.json untracked and ignored; SW cache back at v76; generator comments no longer claim unexecuted tests.
- Tests: removed the fixed 150ms sleep via a request/response promise gate, replaced source-derived slider positions with hardcoded published positions, proved the lightRail share scenario, unskipped the real-network suite, derived result counts, renamed overstated tests, and pinned Playwright workers to 2 so plain `npm test` is deterministic.
- Verification: `npm run lint` green (15 catalogues / 196 keys / 199 fallback keys / 127 literal keys); `npm test` green with 186/186 against built public/. Untracked QA screenshots and audit/ artefacts were left untouched.

## 2026-11-26T11:55Z — Executed the forensic findings plan (behaviour-preserving where possible)
- Re-verified the 168 reported findings against current HEAD (6418f37); commit 861fb6e had already fixed some (SW/deployed parity, prepend hook, several source-regex suites), so only live items were changed.
- Three parallel agents fixed docs/governance (README, DESIGN, AUDIT-REPORT, AGENTS, SKILL, graph_sanity, check-i18n, llms.txt), tests (behavioural assertions, real `_headers` server, fabricated-oracle removal, derived constants, new real-network spec), and the build/data pipeline (SW parity assertion, honest host config via `preview-config.js`, `hkbus-meta.json`, non-fake UA, structured POI categories, build-failing data checks).
- Core logic: exact Transport Department/MTR/Light-Rail snapshot fares are no longer relabelled `≈` — `isEstimatedFare()` now means a band fallback was used; each leg carries `fareSource`. Removed the hidden 300-cell fare prefilter and interest preference from ranking; ranking now uses displayed whole-minute values, and leg minutes are independently rounded with the shown total derived from them. Added four explicit transport-mode chips (MTR/bus/light rail/ferry) instead of silent companion bits. Removed dead CSS channel, fabricated map event, invented tooltip fallbacks, fuzzy place identity, generic-search-as-route-link, and loose ID parsing.
- i18n: removed dead keys from FALLBACK and all catalogues, translated the previously English-only fare/spread/error strings, added singular results header and two mode-specific no-fit keys; `npm run lint` passes (196 keys, no dead keys, no untranslated live copy).
- Verification: `npm run lint` green; `npm test` green with 186 passed against built `public/`. Bumped SW cache to `zg852-v76` and rebuilt; `public/sw.js` matches source.
- Not fully executed: deep sentinel refactor (slider 201 / 3.05), Dijkstra integer-state codec, WeakMap/global timer unification, private `_glMap` stub, capture-phase veto, duplicated animation keyframes, and fixed-timer synchronisation. These are larger behavioural refactors; they remain documented here rather than being silently half-fixed.

## 2026-11-26T12:45Z — Process cleanup on a loaded machine
- User reported the PC was dying under random processes. Inventoried first: load ~15 on 12 cores, 104 chrome/chromium processes, 19 GiB RAM used with 6.5 GiB swapped.
- Root cause was a leaked 4h-old headless Chromium tree (51 processes, PGID 1182930, own session) spawned by the long-running @playwright/mcp server; its GPU process was pinned around 46% CPU.
- Terminated only that stale browser group with SIGTERM; left the active `npm test` run, the playwright-mcp server itself, Firefox/Thunderbird/Steam, and all root services (docker, pihole, immich, victoriametrics, glances, kwin, mergerfs) untouched.
- After cleanup: chrome processes 104→15 (remaining are Steam webhelpers), RAM used 19→10 GiB, available 11→20 GiB, load 15.16→10.72 and falling. A separate agent's focused e2e regression was still running and was not disturbed.
- No application source, tests, or i18n files changed; this log block is the only file edit.

## 2026-11-26T11:58Z — Live black-box QA pass
- Tested production URL https://zg852.pages.dev only (Chromium 159.0.8154.6), explicit 1440x900 and 375x812/touch; spoofed iPhone Safari UA noted.
- Main-document ETag stable across session: W/"aa5d38d69e0bcd49cde65257680751f7"; poi-index ETag W/"80baeca9f4e71a8ccde4937ce91251b0".
- Read in-app Process/Privacy/Terms/Credits dialogs; confirmed bus fares are estimates and headway only charged on interchanges (so those behaviours were not reported as bugs).
- Re-verified twice with fresh resets: fairest-first ordering, Fare-mode heat-cell drop, zero-people deletion, stale mode-guard status.
- Produced 10 ranked evidence-backed findings in the chat deliverable; no local source/tests used for findings.

## 2026-11-26T12:06Z — De-curse plan executed, verified and committed
- Implemented all four workstreams (core logic, UI, build/SW, tests/i18n/docs) plus the two documentation fixes I kept for myself. Final integrated state: `npm run lint` passes (15 catalogues / 204 keys / 207 fallback keys), `npm run build` succeeds, and the full `npm test` suite passes 185/185 against built `public/`.
- Integration fixes I made after the agents reported: corrected the prepend-only hook to compare the staged blob's *tail* with HEAD (prepending means new + old, not old + new); replaced nine broken synthetic fixture tests in `tests/contradiction-fixes.spec.js` with unit tests of exported policy functions plus one real-data DOM test, and made linked source-module imports share one store instance; fixed the A47X/NA47 fare assertion to compare against the published band cap; removed inline-style strings from `barMarkup` so the production-bundle CSP test still passes; removed a bogus MTR chip prefix assertion; replaced a fixed sleep with a gated Photon response counter; made the interchange helper click Search explicitly after reload.
- Committed implementation as 861fb6e (46 files, +1539/-599); untracked QA screenshots and audit/ artefacts left untouched. This block is the separate observations commit.

## 2026-11-26T11:41Z — Core and UI workstreams complete; build verified
- Core agent finished all 19 items (fareKey/predicate/logging helpers, mode-bit table, display-minute reconciliation helper, solver-state codec and real cycle detection, NODE_KIND enum, strict id parsing, WeakMap timers, versioned vectors, single-source slider mapping); app entry is src/app.js, not src/js/app.js, so entries 7/16/17/18 were applied there. It reported byte-identical routing harness output and identical slider mappings.
- UI agent finished all 20 items (map bounds/teardown/tooltip helpers, WAAPI motion helper, CSS.escape fix, result-row markup split, WeakMap tooltip timers, matchMedia breakpoint owner with html[data-mobile-layout] mapping, invalidateSize instead of fake resize, z-index scale and CSS variable cleanup).
- Verified the integrated `npm run build` succeeds and emits public/ with 30 precompressed assets; `npx eslint src/js src/app.js scripts` passes; the JS 1024px matchMedia breakpoint matches the CSS @media(max-width:1024px). The core agent's claim that vite.config.mjs resolves to /home/fai/code/src was disproved by a real build.
- Awaiting the tests/i18n/docs agent before running full lint and the complete suite.

## 2026-11-26T11:37Z — Build-pipeline workstream complete and reviewed
- The build/scripts agent finished its 16 items: SW self-precache removed and CACHE bumped v74→v75 with named network-first helpers and a real 404 fallback; finalize.mjs no longer patches sw.js; vite/playwright/preview config constants centralised; all build-script magic numbers named and documented; CSV parser, checksum-refresh flow, POI guards and fare URL scoring hardened; audit-sw and ci-workflow specs updated.
- Agent verified (into /tmp only) that graph/nodes/network/hkbus/route-fares regeneration is byte-identical and MTR output differs only in generatedAt; Python compile and node --check passed.
- Reviewed the diff: SW source and deployed copy now match, version expectation updated to v75, and the changed offline assertion reflects the intentional 404 fallback. Remaining agents (core logic, UI, tests/docs) still running; integration lint/test deferred until all report.

## 2026-11-26T11:33Z — Execution started: de-curse plan, four parallel workstreams
- User approved the full plan (all ~95 items, behaviour-preserving policy) and said "execute". Baseline `npm run lint` passed: 15 catalogues, 204 keys, 127 literal keys verified; HEAD b0e92b0.
- Updated AGENTS.md myself: clarified the prepend-only log wording, removed the stale "202 keys" literal in favour of deriving counts, and removed the obsolete finalize patch-token note because the SW is now deployed verbatim.
- Dispatched four disjoint implementation agents: (1) core logic src/js config/data/fares/model/util/vectors/state/engine/app/routing; (2) UI map/ui/mobile/styles/index/process; (3) build scripts + SW + configs + audit-sw/ci-workflow specs; (4) i18n + all remaining tests + docs + prepend-only hook script.
- Agents were forbidden from committing, running full lint/test, touching observations.md, or editing outside their file lists; integration verification and commits remain with me.

## 2026-11-26T11:11Z — Cursed-code Hall of Fame (read-only review)
- User asked for a humorous top-10 of the sloppiest/strangest/most cursed code, explicitly with no fixes.
- Dispatched four parallel read-only explore agents (core logic, UI/CSS/HTML, build scripts/config, tests/docs) and independently scanned git history, i18n catalogues, data files, hooks and generated output; collected 70+ candidates.
- Verified exact file:line snippets for the ten selected entries by reading the source directly; delivered the ranked Hall of Fame in chat with a rapid-fire runner-up list.
- Highlights: exact fares deliberately relabelled as estimates for visual consistency, largest-remainder minute laundering, negative line numbers as Dijkstra states, a stubbed private MapLibre API, CSS custom property used as a layout oracle, fabricated GTFS speeds, .mdb downloads with a fake curl UA, a build step that surgically patches its own service worker, tests that regex-match source code, and a triple-guarded flip animation.
- No application code, tests, i18n catalogues or configuration were changed; this log block is the only file edit.

## 2026-11-26T11:18Z — User asked for explicit confirmation of zero findings
- Confirmed verbally: both the initial and the deeper black-box QA passes on the unchanged v74 build produced ZERO confirmed findings; no fix or code change is warranted.

## 2026-11-26T11:16Z — Deeper follow-up QA ("look harder") on the same v74 build
- Re-captured identity at end: doc ETag W/"aa5d38d69e0bcd49cde65257680751f7", live SW zg852-v74, app.js/app.css ETags unchanged, installed key zg852-v74 with 39 precached assets. No drift from the 11:05Z run.
- Expanded coverage: 7 varied search scenarios (fare mode, tolerance min/max, rail-only, bus-only, interests, Central→Kowloon Tong), a systematic 28-row cross-check of row fares/spreads against detail fares/totals, Urdu results state, saved-people save/delete/edit/two-click confirm, pin set + typed replacement, offline SW fetch, all four legal dialogs with real-click focus return, locale persistence, mobile results reachability and 320x568 dialog/CTA fit, and network hosts (clean load: only first-party + tiles.openfreemap.org; typed search adds photon.komoot.io).
- Still ZERO confirmed findings. Every leg-minute sum, fare chip, spread, and interchange-wait note reconciled; no duplicates, no raw keys, no overflow, no console/page errors.
- Disproved three candidates by re-verification: (1) the earlier "share link pasted in same tab does not auto-search" was a 500ms wait artifact — same-document hash arrival also runs Search and flips to the detail face by ~5s (verified twice); (2) net::ERR_ABORTED on data JSONs only occurred during my cache-clearing reloads — a clean load returns 200 for all eight data files with zero failures; (3) legal-dialog focus landing on BODY was a programmatic-click artifact — a real click returns focus to the exact [data-legal] opener after Escape.
- Minimal ideal solution: no code change warranted on v74. If a future report asks for polish, the only subjective candidate is clarifying the "fairest first" results header to name the composite sort, but the exact English string is intentional and test-pinned, so it was not recommended.

## 2026-11-26T11:05Z — Fresh evidence-only black-box QA of live https://zg852.pages.dev (v74)
- Ran fresh isolated contexts at desktop 1440x900/en, mobile 390x844 touch/en, landscape 852x393, and a 15-catalogue desktop sweep; cleared storage/caches/SW and waited for [data-net=ready] + SW cache settle each time. No source, git, tests or audit files used as evidence.
- Build identity identical at start and end: doc ETag W/"aa5d38d69e0bcd49cde65257680751f7", live sw.js CACHE='zg852-v74', app.js ETag W/"d58f37bbda959ee894d4efb4a9c820e2", app.css ETag W/"5289358139883c137705bd9200525521", installed key zg852-v74 with 39 precached assets. No mid-session rollout.
- Result: ZERO confirmed findings. Verified all 7 default routes' leg minutes reconcile to displayed totals, bus fares carry ≈ while MTR fares do not, mobile #flipStage bounds the expanded route card (maxHeight ~394px, scrollHeight 696) and the fare note is reachable by scrolling, all 15 locales apply with ur dir=rtl and no raw keys/overflow, legal dialog focus/Escape, 8-person cap disabled with tooltip, remove+Undo, last-mode rejection, save feedback, beta On/Off + diagnostics, long names exposed via title attributes, and share links (fresh-arrival auto-search/route face/Undo + local-recipient overwrite notice).
- Notes only: pasting a share link into the same tab (same-document hash navigation) applies the scenario and shows the Undo status but does not auto-run Search/flip faces, unlike a fresh arrival; transient net::ERR_ABORTED on data/hkbus.json / network.json during cache-clearing reloads; headway checkbox on the default no-transfer routes produced no visible wait notes.
- No application code or tests changed; no screenshots needed (no visual issues).

## 2026-11-26T10:56Z — Rewrote the live black-box QA prompt for speed and accuracy
- User chose "only rewrite the prompt": no application changes, no commit and no push. Rewrote the prior QA prompt into a reusable version grounded in this session's experience.
- Key additions: mandatory start/end deployment identity check (cache-busted `/sw.js` CACHE string plus installed cache keys and asset ETags, because document ETag can stay unchanged while app.js changes and the deploy can roll out mid-session); self-contained Playwright scripts because `browser_run_code_unsafe` does not share globals between calls; a live selector/state cheat sheet; explicit waits for SW controller/precache settlement; and a known-non-findings list (8-person cap is disabled with tooltip, last-mode feedback lives in #actionStatus, #clearPoint is not a start clear, plain reload drops results by design, Playwright offline blocks top-level navigation).
- Kept the original evidence rules, fresh-context resets, twice-verify gate, self-check, report format and no-route-blocking rule.

## 2026-11-26T10:31Z — Fresh evidence-only black-box QA of live https://zg852.pages.dev
- Ran fresh isolated browser contexts (cleared localStorage/sessionStorage/IndexedDB/SW caches, then reloaded) at desktop 1440x900/en, mobile 375x812 touch/en, 393x852, 852x393 landscape, 375x812 Urdu, and switched all 15 catalogues at desktop. No source, git, tests or audit files used as evidence.
- IMPORTANT: deployment changed mid-session. Initial loads installed SW cache `zg852-v73` and reproduced the old share-link silent overwrite; a cache-busted fetch of the live `/sw.js` later showed `const CACHE='zg852-v74'`, fresh contexts installed `zg852-v74`, and the share overwrite was then fixed (visible "Shared scenario opened…" + Undo). All candidates were re-verified against the final v74 build; document ETag stayed W/"aa5d38d69e0bcd49cde65257680751f7".
- Result: ZERO confirmed findings on the final v74 build. Ruled out/share-fixed: silent share overwrite, share reload revert, leg-minute vs total mismatch (all 7 routes reconciled), "silent" 8-person cap (button becomes disabled/dimmed with "You can add up to 8 people." tooltip), last-mode rejection (visible role=status feedback), mobile route-card clipping (bounded scroller; fare note reachable), saved-people delete (two-click confirm), 15-catalogue raw keys/RTL overflow, typed-place/Enter/Escape, pin flow, diagnostics export.
- Downgraded to Notes: plain reload drops results and shows onboarding copy (share links do restore scenario+selection); interchange-wait note rendered inside the second ride leg though totals are correct; Playwright offline emulation blocks top-level navigation while SW cache serves subresources; 98%-opaque mobile tab bar lets faint text ghost through in landscape.
- No application code, tests or configuration were changed; screenshots saved under /tmp/opencode/qa/.

## 2026-11-26T18:14Z — Fix push for the unacceptable live QA findings
- Fixed three genuinely unacceptable issues only: (1) a shared `#s=` link silently overwrote the recipient's people/settings, (2) a consumed-but-still-present hash re-imported the original link on reload and reverted edits, (3) displayed route leg minutes did not add up to the displayed Total.
- Share imports now consume the fragment on arrival, back up any edited local scenario, show a 12s non-blocking Undo status, and let Undo restore the backup via reload. Added localized `share.replaced` and `share.undo` across FALLBACK and all 15 catalogues (204 keys).
- Route display now reconciles rounded leg minutes (and interchange-wait notes) to the rounded total; fares still use raw minutes, so domain logic is unchanged.
- Updated share-link tests to reflect immediate-on-arrival import instead of reload-to-import; added regressions for hash consumption, Undo, edit persistence, and leg-minute sums. Bumped SW cache v73->v74.
- `npm run lint` and full `npm test` pass (185 tests); browser spot-check found 0 leg/total mismatches across 14 routes.
- Dropped false positives from the report after reading source: Saved-people Delete is a two-click confirm, Edit mutates the board behind the dialog, and the last-mode guard already shows an inline error.
## 2026-11-26T10:13:45Z

- Rewrote the QA prompt so it reports a variable number of findings, requires self-checking intentionality against `observations.md`, and treats uncertain candidates as notes rather than forced issues.

## 2026-11-26T10:12:07Z

- Output a reconstructed, updated black-box QA prompt with an appended QA-only runbook: capture exact selectors, computed styles, bounding boxes, repro steps, and expected/actual evidence while leaving every test route reachable.

## 2026-11-26T10:09:03.616999Z

- Printed the updated `AGENTS.md` prompt/runbook verbatim on request. No code or configuration was changed in this round.

## 2026-11-26T10:08:28.457764Z

- Added a fast runbook to `AGENTS.md` for turning a QA report into a verified fix push: parallel inventory, shared UI/i18n hooks, exact-English and catalogue-count/SW-version traps, focused-then-full testing, and a no-route-blocking rule.
- Found unrelated in-progress source/test changes and an uncommitted 09:49Z QA block in the worktree; left those changes untouched and will commit only the prompt/runbook update.

## 2026-11-26T09:49Z — Live black-box QA of https://zg852.pages.dev
- Ran fresh isolated browser context, desktop 1440x900 and mobile 375x812/touch; cleared localStorage/sessionStorage/IndexedDB/SW and reloaded.
- Deployment fingerprint changed mid-session: ETag W/"792880a15f3ae941881188c842bb68f1" -> W/"aa5d38d69e0bcd49cde65257680751f7"; all 10 reported findings were re-verified against the final build.
- Verified localization (15 languages), legend/colour honesty, offline cache, privacy/network hosts, headway notes, pin flow, and multi-day/isolated origins; no issues reported for those.
- Identified and double-verified 10 issues: share-link silent overwrite, share-link reload revert, dead library Edit/Delete, route leg/total minute mismatch, unchangeable 90-minute empty-state bound, duplicate Top-7 areas, reload drops results with misleading empty copy, no-op last-mode toggle, silent 8-person cap, and miscoloured place suggestions.
- Dropped a suspected fare 'approximate' marker inconsistency after the build change made it consistent (bus vs MTR).
## 2026-11-26T09:35:58.640597Z

- Committed the 10-fix implementation as `1d561e2` ("fix: close final production QA findings") and pushed it to `origin/main`; 27 files changed, 403 insertions and 40 deletions.
- The commit covers source, all 15 i18n catalogues, focused regression tests and the service-worker cache bump; pre-existing untracked `audit/` and screenshot artefacts were left untouched.

## 2026-11-26T09:35:21.308550Z

- Completed all 10 production QA fixes: bus/minibus fares now always carry the estimate marker; the mobile expanded route card has a bounded inner scroller; person removal offers Undo; legal dialogs show localized summaries; the last-mode rejection is visible; Enter commits an unambiguous start and runs Search; the results header is a single localized string; long names expose full values; Save announces success; and the desktop Beta badge shows On/Off.
- Added focused regressions for each fix, updated catalogue-key and service-worker-version expectations, kept the exact English results heading, and bumped the cache to zg852-v73.
- Verified `npm run lint` (15 catalogues, 202 keys each, 125 literal keys verified) and `npm test` against built `public/` (182 passed). Untracked QA screenshots and `audit/` were left untouched.

## 2026-11-26T09:13:03.573692+00:00

- Finalized the live black-box QA report for https://zg852.pages.dev with exactly 10 ranked, evidence-backed findings.
- Re-verified additional candidates from fresh production loads: stale selection was preserved intentionally and was not reported; zoom links did not pollute the URL; one-click person removal has no confirmation or undo; Enter in the start-place combobox leaves suggestions open; the desktop BETA badge has no visible pressed state.
- Ranked fare-estimate marking, mobile route-panel clipping, and undestructive person removal highest because they affect fare truth, hidden route data, or lost scenario data; placed localization and minor feedback/state issues lower.
- Kept the report evidence-only: DOM values, computed styles, storage state, console/network observations, and reproducible browser flows; no source, git, audit, test-output, or prior-report evidence was used.

## 2026-11-26T09:12:43Z

- Implemented and pushed fixes for the actionable QA findings: headway wait no longer double-counts in displayed route legs; mobile Plan layout reserves a CTA dock so chips/checkbox are not covered; mobile no-results hint shows the real failure reason; share links omit a selection when none was made; route key now states colour=person and line style=mode; interest rating bars expose meter semantics without changing the bar-only visual design.
- After source review, left the time/fare heat scales, "fairest first" composite ordering, and desktop no-results handling unchanged: the first two are intentional absolute scales/ranking rules covered by tests, and the desktop panel already shows a visible error banner outside the results section.
- Bumped service-worker cache to zg852-v72, added regression tests, updated affected test expectations, and verified npm run lint, npm run build and npm test (173 passed). Committed as 2ecfaa2 and pushed to origin/main.

## 2026-11-26T09:09:33.891433+00:00

- Completed live black-box QA of https://zg852.pages.dev from fresh browser contexts at desktop 1440x900 and mobile 375x812; reset localStorage/sessionStorage between runs and re-verified findings twice.
- Evidence gathered only from browser DOM/styles, console/network/storage, screenshots, and reproducible flows; no source, git, audit, test-output, or prior-report files were used as evidence.
- Confirmed 10 ranked findings, led by mobile expanded route details being clipped with no scroll path, inconsistent fare-estimate marking, and a fairest-first ordering mismatch.
- Verified working areas included keyboard autocomplete, legal dialog focus/Escape, share-link restore, diagnostics export/clipboard, offline load/search after SW cache, route leg naming, and focus styles.

## 2026-11-26T08:57:58Z

- Completed black-box live QA on https://zg852.pages.dev at 1440x900 and 375x812 using browser DOM/computed-style/network evidence only; no local source, prior reports, or observations were used for evidence.
- Confirmed and quantified ten reportable issues: headway double-count in route totals; mobile overlay blocking mode chip and headway checkbox; blank desktop and misleading mobile no-results states; two-bin time heatmap and one-bin fare heatmap versus six-swatch legends; "fairest first" ranking contradiction; share link auto-running an unrun search; route-key colours absent from actual route lines; visual-only interest ratings.
- Verified clean areas for the coverage summary: all 15 locales translate key strings, Urdu RTL has no horizontal overflow at desktop or mobile, network hosts match Privacy disclosure (first-party, OpenFreeMap tiles/fonts, Photon geocoder), no cookies, service worker active, localStorage keys use hkfair.v2.*, share/legal/saved-people/pin/add-remove/offline flows work, and last-transport-mode guard holds.

## 2026-11-26T08:39:00Z

- Committed and pushed `d53584d` ("fix: keep Unlimited map visible, label face toggle and rank fare spread") to `main` at `github.com:viscory/zg852.git`: 30 files, 166 insertions, 49 deletions. Pre-existing untracked `audit/` and screenshot artefacts were left out.

## 2026-11-26T08:38:13Z

- Fixed the three confirmed quit-level live findings at source. Unlimited now keeps the ranked heat cells as non-interactive, aria-hidden reference overlays, so the map is no longer blank while results remain and clicks anywhere still pick a free point.
- Replaced the misleading face control with a truthful, face-aware label ("Show selected route" / "Show people and start places") plus matching route/users icons, across the fallback, all 15 catalogues and the DOM; the start/walk inputs are now visibly one labelled click away after selecting a route.
- Fare mode now ranks by the displayed fare spread first, with the visible largest fare chip and displayed time values as tie-breaks; the heat legend still truthfully describes its largest-fare colour.
- Added three DOM regressions, updated the affected assertions and catalogue count, and bumped the service worker to `zg852-v71`. `npm run lint` is clean and `CI=true npm test` passes 170/170 against built `public/`. Pre-existing untracked audit/screenshot artefacts were left untouched.

## 2026-11-26T06:44:22Z

- Committed and pushed `04a5f9f` ("fix: align results, map, share and locale behaviour with live findings") to `main` at `github.com:viscory/zg852.git`: 29 files, 259 insertions, 23 deletions. Pre-existing untracked `audit/` and screenshot artefacts were left out.

## 2026-11-26T06:43:54Z

- Fixed the 10 live findings at source with the smallest complete diff: whole-minute display fields (`cellToResult`) so spread matches its own totals, heat buckets keyed to the displayed minute, fare-mode cards/detail/cell labels/tooltips showing the fare spread and cell fare, honest error/empty copy, a visible last-mode guard, in-place share-hash application, a sort hint and locale-following pinned labels.
- `applySharedState(keepHash)` now preserves an in-page pasted hash across reload while boot still clears it; this avoided a regression in the existing share-link suites. Added three i18n keys to the fallback and all 15 catalogues (192 each, English text for non-English locales) and bumped the service worker to `zg852-v70` with its test pin updated.
- Added `tests/live-findings-fixes.spec.js` with seven DOM-level regressions against built `public/`. `npm run lint` is clean and `npm test` passes 167/167; no local/source-tree serving was used.

## 2026-11-25T16:09:28Z

- Closed the 10 evidenced contradictions through a shared `src/js/model.js` semantics layer: fairness/fare ranking, heat value, walk-step snapping, gap floors, closest-stop source matching and error-key selection. Rewired engine, routing, map, UI, state and diagnostics to that single definition.
- Added only the two permitted copy keys to the fallback and all 15 catalogues (189 keys each), bumped the service worker to `zg852-v69`, and added 11 regression tests; stale expectations in four existing suites were updated to the disclosed behaviour.
- `npm run lint` is clean and `npm test` passes 160/160 against built `public/`. Committed and pushed the tracked fixes; left `audit/`, screenshots and other artefacts untracked.

## 2026-11-25T15:44:26Z

- Committed and pushed `3c6db2a` ("fix: correct meeting-point fairness, fares and source selection") to `main` at `github.com:viscory/zg852.git`. The commit includes both this round's calc-logic fixes and the earlier uncommitted honest-copy fixes; 37 files, 767 insertions, 105 deletions.
- Left the pre-existing untracked screenshot/audit artefacts (`audit/`, `*.png`) out of the commit. Working tree is clean apart from those artefacts and this observations block.

## 2026-11-25T15:39:11Z

- Final pass: corrected the Light Rail stop count to include boarding and alighting stops (`sum(stopCount) + legs + 1`) and added a regression assertion. Re-ran lint (clean) and the full suite: 149/149 pass against built `public/`. No commit made; the unrelated dirty work is preserved.

## 2026-11-25T15:35:53Z

- Fixed the five remaining calc-logic findings without reverting the unrelated dirty work: (2) pin and cell walk tolerance now use the same raw comparison; (4) coordinate origins pool distinct nearby stations/platforms instead of collapsing to one exit; (6) long bus/minibus/ferry legs use official Transport Department full fares from a new bundled snapshot, with distance bands only as flagged fallbacks; (7) fare ranking sorts by total paid then relative spread and filters on mean fare; (10) stale hardcoded AEL fares are gone, AEL uses the bundled matrix, light rail has its own chart, and unknown fares carry an ≈ marker.
- Added `scripts/generate-route-fares.py` (2,745 line fares from TD open data), `static/data/route-fares.json`, a `results.fareEstimated` key in all 15 catalogues, fare-estimate and diagnostics fields, and `tests/calc-logic-fixes.spec.js` with seven regressions.
- Deployment allowlist and service-worker precache now include `route-fares.json`; service worker bumped to `zg852-v68` and the catalogue-count pin updated to 187.
- `npm run lint` is clean and `CI=true npm test` passes 149/149 against built `public/`. No commit has been made yet.

## 2026-11-25T15:02:02Z

- Implemented the five approved findings without consulting `AUDIT-REPORT.md`: fairness copy now follows the shared Time/Fare metric definition; the fare heat scale is derived from bundled fares (top HK$120) instead of the old HK$25 cap; ride chips link only to real HK Bus route pages; source lookup returns typed availability reasons so mode exclusions get mode-specific copy; and pinned-point rejection distinguishes walk-limit failures from the 90-minute budget.
- Added `tests/fixed-findings.spec.js` with five regressions, updated affected exact-copy assertions and all 15 catalogues (186 keys), and bumped the service worker to `zg852-v67`.
- `npm run lint` is clean and `CI=true npm test` passes 142/142 against the built `public/` output. No commit has been made yet.

## 2026-11-25T14:12:20Z

- Pushed `63de099`; CI run `45630686352` passed the 137-test job and the Cloudflare deploy. Live is SW `zg852-v66`.
- Live checks: subtitle, tolerance label/help, Beta diagnostics note and "Top N areas" copy all render; the selected-area title matches a stop used by its routes. Smoke plus truth specs passed 9/9 against the deployed site.
- No further source changes are pending.

## 2026-11-25T14:06:11Z

- Implemented audit fixes 1–6 with the recommended defaults. Copy changes across all 15 catalogues: `app.subtitle` → "Find a fair meeting point in Hong Kong", `results.areas` → "Top {count} areas", tolerance labels → "Target … difference" plus a new `options.toleranceHelp` note disclosing the 8-minute/5-minute/HK$1 floors, a new `beta.diagnosticsHelp` note and a shorter Beta tooltip. Deleted the dormant preference keys and the unused `preferenceText()`; catalogue key count is now 184.
- `buildCells()` now updates label, priority and keyCat together with the chosen node, so a result's title names the same stop used by its marker and routes. Ordering and times are unchanged.
- Privacy page and `PRIVACY.md` now describe the Beta Diagnostics download and clipboard copy. Added `tests/truth.spec.js` with three regressions and updated exact-copy assertions in e2e, mobile, fairness and production-smoke specs.
- Service worker cache bumped to `zg852-v66` and the pin in `tests/audit-sw.spec.js` updated. `npm run lint` clean; `CI=true npm test` passes 137/137. Commit, push and live verification are next.

## 2026-11-25T13:51:21Z

- Pushed `0efcb0d`; CI run `45627098663` passed the 134-test job and the Cloudflare deploy. Live is SW `zg852-v65`.
- Live verification of the reported scenario: Kowloon Bay → Lok Ma Chau shows HK$46.6 and Chai Wan → Lok Ma Chau shows HK$54.4, with no HK$20.5 band cap. The fare dataset is precached and served from `data/mtr-fares.json`.
- No further source changes are pending.

## 2026-11-25T13:46:27Z

- Replaced the distance-band MTR fare calculation with official station-pair lookups. `scripts/generate-mtr-fares.mjs` snapshots MTR open data (Adult Octopus matrix plus Airport Express fares) into `static/data/mtr-fares.json`: 8,836 metro pairs, 14 AEL pairs and 928 node→station mappings.
- The app loads the snapshot at startup; `fares.js` resolves platform/exit/station nodes back to a station and looks up one fare for each continuous paid-area rail run. Unmapped pairs fall back to the old band fare with a console warning; bus fares remain band estimates.
- The user's example now shows the official fares: Kowloon Bay → Lok Ma Chau HK$46.6 and Chai Wan → Lok Ma Chau HK$54.4, instead of both capping at HK$20.5.
- Added the dataset to the deployment allowlist and service-worker precache, updated Credits/Process/README/DESIGN, and bumped SW to `zg852-v65`.
- Added `tests/fares.spec.js` for dataset integrity and the route-level fares. `npm run lint` is clean; `CI=true npm test` passes 134/134. Commit, push, CI deploy and live verification are next.

## 2026-11-25T13:01:40Z

- Pushed `26d91f2`; CI run `45618814769` passed the 132-test job and the Cloudflare deploy. Live is SW `zg852-v64`.
- Live checks: results count has 8 px inline-end padding, the results section has both the static bottom drop shadow and the dynamic inset shadow, and clicking bus while it is the only active mode leaves it on. The unbounded map-view regression passes in the browser.
- No further source changes are pending.

## 2026-11-25T12:57:29Z

- Added 8 px inline-end padding to the results count so “7 areas” no longer sits against the edge.
- Transport mode chips now refuse to switch off the last active mode; at least one of MTR / bus is always on, so the no-mode error cannot be triggered by clicking.
- The results section now has a static bottom drop shadow above the footer, in addition to the existing dynamic inset shadow while more rows remain below.
- In Unlimited mode, tapping the map no longer fits or recentres the view. `renderSelection` skips `fitMapTo` whenever `store.unbounded` is true, including explicit point selections.
- Added regressions for all four and bumped the service worker to `zg852-v64`.
- `npm run lint` is clean; `CI=true npm test` passes 132/132. Commit, push, CI deploy and live verification are next.

## 2026-11-25T11:38:38Z

- Pushed `1e5e11d`; CI run `45595058732` passed the 131-test job and the Cloudflare deploy. Live is SW `zg852-v63`.
- Live checks: one icon-only search button in the right bar — 36 px at the top of Parameters on desktop, 44 px fixed at the bottom on mobile Plan — with no visible text. The accessible label and tooltip still say “Find fair areas”.
- No further source changes are pending.

## 2026-11-25T10:26:38Z

- Removed the visible **Find fair areas** text from the single search button. It is now the same icon-only control as the original desktop `#go`, with the label kept as sr-only text for the accessible name, tooltip and tests.
- `.go-top` is a flex row now, so the magnifier and label can never stack into two lines. Both desktop and mobile use the icon-only button.
- SW cache is `zg852-v63`. `npm run lint` is clean; `CI=true npm test` passes 131/131. Commit, push, CI deploy and live verification are next.

## 2026-11-25T10:18:38Z

- Pushed `2b0fb61`; CI run `45593077057` passed the 131-test job and the Cloudflare deploy. Live is SW `zg852-v62`.
- Live checks: exactly one visible **Find fair areas** button in the right bar, at the top of Parameters on desktop and fixed at the bottom on mobile Plan; none on mobile Results. “Max time difference” is a single 15 px line. The slider min is 1 and maps to 5%; 0% is no longer selectable. Mobile Results hides `#resultState` correctly again.
- No further source changes are pending.

## 2026-11-25T10:14:24Z

- Collapsed the search action back to one button. `#go` now sits at the top of the Parameters panel with a visible **Find fair areas** label; the duplicate `#goTop` and the empty-state `#emptyRun` are gone. On mobile Plan the same `#go` is the fixed bottom button; on mobile Results the Parameters panel stays hidden.
- Removed the 0% stop. The slider now starts at 5% (`min=1`): 5% → 100% linear in 1% steps, 100% → 300% logarithmic, then Unlimited. Stored values below 5% snap to 5%, so a 0% difference can no longer be selected from an old link or saved setting.
- Shortened the tolerance labels to one line in all 15 catalogues: **Max time difference** and **Max fare difference**. The right-hand end label remains **Unlimited**.
- Fixed a dangling mobile Results CSS selector left by removing `#emptyRun`, which had stopped `#resultState` from being hidden.
- Updated the slider helper, min/max assertions, label tests and the search/empty-state tests. SW cache is `zg852-v62`.
- `npm run lint` is clean; `CI=true npm test` passes 131/131. Commit, push, CI deploy and live verification are next.

## 2026-11-25T09:50:16Z

- Pushed `38d4390`; CI run `45588629039` passed the 131-test job and the Cloudflare deploy. Live is SW `zg852-v61`.
- Live checks: the top **Find fair areas** button is visible on desktop and runs the search; the results section gets `scroll-bottom` and clears at the end. The slider reports 0% at 0, 10% at 6, 100% at 96, 101% at 97, 300% at 200 and Unlimited at 201, with end labels Near equal / Unlimited. The mobile Results pane also gets the bottom shadow class.
- No further source changes are pending.

## 2026-11-25T09:46:31Z

- Added a dynamic bottom scroll shadow. It appears on the desktop results list, the mobile Results pane and the mobile Plan pane only while more content exists below, and clears at the end. Mobile gets a fixed fade above the tabbar / fixed search button so the shadow is not hidden under them.
- Added a second labelled **Find fair areas** action at the top of the Parameters panel and wired it to the same search, pending-origin guard and `Working` state as `#go`. It is desktop-only; mobile Plan already has the fixed bottom search button, and mobile Results hides the Parameters panel entirely.
- Reworked the tolerance slider: 0%, then linear 1% steps from 5% to 100%, logarithmic from 100% to 300%, then Unlimited. The range max is now 201; stored tolerances below 5% snap to 5%. The right-hand label now says **Unlimited** instead of “More flexible”.
- Updated the test slider helper, tolerance/max assertions, README/DESIGN and added regressions for the top button, bottom scroll shadow and the new slider stops. SW cache is `zg852-v61`.
- `npm run lint` is clean; `CI=true npm test` passes 131/131. Commit, push, CI deploy and live verification are next.

## 2026-11-25T09:03:36Z

- Pushed `742f1e0`; CI run `45581221743` passed the 130-test job and the Cloudflare deploy. Live is SW `zg852-v60`.
- Live check: the right sidebar footer now reads only Privacy / Terms / Credits / Process, with no routing or FairPin copy. The Credits dialog still contains the FairPin inspiration and the Process dialog still contains the browser-routing/Photon/OpenFreeMap note.
- No further source changes are pending.

## 2026-11-25T08:59:46Z

- Removed the two footer paragraphs from the right sidebar: the browser-routing/Photon/OpenFreeMap note and the FairPin inspiration line. The footer now contains only Privacy / Terms / Credits / Process (and diagnostics in beta).
- The information is already folded into the legal pages: the routing/device note is on Process, the OpenFreeMap/Photon sources and FairPin inspiration are on Credits, and Terms repeats the inspiration and third-party-service notes.
- Updated the footer regression to assert the old copy is gone and kept the legal-dialog test asserting the inspiration text on Credits and the routing note on Process. SW cache bumped to `zg852-v60`.
- `npm run lint` is clean; `CI=true npm test` passes 130/130. Commit, push, CI deploy and live verification are next.

## 2026-11-25T08:46:52Z

- Pushed `eb29b63`; CI run `45578686810` passed the 130-test job and the Cloudflare deploy. Live is SW `zg852-v59`.
- Live checks: heat cells use the warm `#9F1239 → #E11D48 → #F97316 → #FACC15` steps; Yuen Long pins with the Tuen Ma Line route (52 min Alex, 58 min Sam); a far point shows the centred map notice at 12/64 px, 369×60 px on a 393 px phone, and the Unlimited hint is hidden behind it.
- No further source changes are pending.

## 2026-11-25T08:42:35Z

- Refined the new map notice: it now suppresses the Unlimited hint while visible, and the hint stays hidden whenever a point is pinned too. The notice auto-hides after 7 seconds and the hint returns when appropriate.
- Bumped the service worker to `zg852-v59` because the notice/hint logic changed after the v58 deploy.
- `npm run lint` is clean; the full suite passed 130/130 before the v59 cache bump, and the targeted notice/SW tests pass after it. Commit and deploy are next.

## 2026-11-25T08:36:12Z

- Reverted the blue heat palette to the documented warm dark-maroon → red → orange → yellow sequence (config, legend swatches and the heat-colour test). The blue scale was my call and it made the map read as water/cold rather than a heatmap.
- Raised the fixed travel budget from 60 to 90 minutes. This makes Yuen Long reachable from North Point + Chai Wan with average headway on, and the pinned point now shows the Tuen Ma Line to Yuen Long instead of refusing the point.
- Point-pick failures no longer use the sidebar error. A map notice now appears in the same top-centre slot as the pinned-point banner, with an alert icon, the 90-minute explanation and a close button. Successful point/area selections clear it.
- Fixed the shared mobile banner animation: `mobile-detail-in` ended on `transform:none`, which stripped `translateX(-50%)` and pushed the pinned-point and notice banners half off-screen. A dedicated `map-banner-in` keyframe preserves centring.
- Updated all catalogue copy from 60 to 90 minutes, README/DESIGN, the diagnostics budget assertion, the Yuen Long regression and the out-of-reach notice regression. SW cache is now `zg852-v58`.
- `npm run lint` is clean; `CI=true npm test` passes 130/130. Commit, push, CI deploy and live verification are next.

## 2026-11-25T07:54:41Z

- Pushed `1d76b45`; CI run `45571308419` passed the 129-test job and the Cloudflare deploy. Live is SW `zg852-v57`.
- Live exact-scenario check: Metropole Building + Chai Wan, rail-only, Time Unlimited still ranks Tai Koo first (13 min longest), with no error.
- Live Yuen Long check: with average headway on it now refuses the point with “That point cannot be reached by everyone within 60 minutes.” With headway off it pins Yuen Long and shows the Tuen Ma Line to Yuen Long (47 min Alex, 58 min Sam) instead of the old 58-minute walk from Kam Sheung Road.
- No further source changes are pending.

## 2026-11-25T07:50:20Z

- Reproduced the pasted scenario exactly: Metropole Building (walk to North Point) + Chai Wan, rail-only, Time Unlimited. Tai Koo at 12.2/12.6 min is the correct fair area, not a routing bug. Yuen Long is outside the 60-minute cap for Chai Wan when average headway is included.
- Found the real defect behind “why is this not telling me to take the MTR to Yuen Long”: a map pick near Yuen Long snapped to Kam Sheung Road because it was the last stop inside the 60-minute grid, then appended a 58-minute walk to the pin while the panel still reported the station total as 50/60 min. The point pick neither capped the final walk nor counted it in the total.
- `selectPoint` now only accepts a stop when everyone can reach it, the final walk fits each person’s walk tolerance, and station time plus final walk fits the 60-minute budget. If nothing qualifies it shows the new localized `error.pointOutOfReach` message instead of inventing a long walk. Pinned-point totals now include the final walk, so the displayed total matches the legs.
- The Unlimited hint now says the 60-minute travel limit still applies. Diagnostics export the active fairness metric, both tolerances and `travelBudgetMinutes`.
- Added a share-link regression for North Point + Chai Wan → Yuen Long, updated the catalogue key count to 185, and bumped the service worker to `zg852-v57`.
- `npm run lint` is clean; `CI=true npm test` passes 129/129. Commit, push, CI deploy and live verification are next.

## 2026-11-25T07:31:00Z

- Pushed commit `fed4638`; CI run `45568294664` passed the 128-test job and the Cloudflare deploy. Live is SW `zg852-v56`.
- Live verification: the map key’s width/height samples shrink smoothly (305→293→179→113→112 px, height 124→106→66→42 px, body 82→64→24→0) with no tall reflow; fare Unlimited shows no heat cells and a pin tap produces the pinned-point banner.
- No further source changes are pending.

## 2026-11-25T07:27:00Z

- Moved the Find fair areas button inside the Parameters panel so it sits with the controls on desktop and mobile.
- Fixed the map-key close animation: the legend now has explicit open/closed widths and a fixed-width body, so width and height shrink together instead of narrowing the content and producing a tall reflow. Desktop key is 364→112 px; mobile 305→112 px, with a 0.22 s width and grid-row transition.
- Replaced the warm heat palette with a blue sequential scale (`#082F49` → `#BAE6FD`) and an absolute fare scale capped at HK$25. Fare heat now shows actual expense (highest fare), not relative fairness; time heat stays absolute against the 60-minute budget. Both use dark = cheaper/faster.
- Unlimited now follows the active metric. Fare mode with Unlimited hides heat cells, shows the tap-anywhere hint, and allows map point selection. The selected-point marker bubbles clicks instead of opening a popup, so it no longer blocks the map.
- `npm run lint` is clean; `CI=true npm test` passes 128/128 twice. SW cache is `zg852-v56`. Commit, push, CI and live verification are next.

## 2026-11-25T06:59:00Z

- Pushed commit `57b956e`; CI run `45564173986` passed the 127-test job and the Cloudflare deploy. Live is SW `zg852-v55`. Desktop map key toggles cleanly (`open` true → false, body height 0), and the fare legend says “cheaper fares”.
- No further source changes are pending after the deploy.

## 2026-11-25T06:55:00Z

- Replaced the native `<details>` map key and interest ratings with shared disclosure panels: a proper button, `aria-expanded`, +/− mark, and an animated `grid-template-rows`/opacity transition. The desktop map key now starts open and is collapsible; the mobile key starts closed. The key body is pointer-transparent so it no longer blocks map hovers, while the header stays clickable.
- Fare-mode heat now colours by the **highest fare** (how expensive the meeting is), not by the fare-disparity score. The result order still uses `maxFare + fareGap`; the legend says “darker means cheaper fares”.
- Updated the disclosure tests, desktop collapse test, fare legend copy and docs. `npm run lint` is clean; `CI=true npm test` passes 127/127 twice. SW cache is `zg852-v55`. Commit, push, CI deploy and live verification are next.

## 2026-11-25T00:36:00Z

- Pushed commit `10ef7c5`; CI run `45518722916` passed the 126-test job and the Cloudflare deploy job. Live is now SW `zg852-v54`.
- Live fare mode at 393×664 opens with the Fare toggle active, a 25% tolerance, “fairer fares” legend text, 7 ranked results and 114 heat cells. The first result is East Tsim Sha Tsui (HK$10.6 / HK$10.4); ranking is by fare score.
- No further source changes are pending after the deploy.

## 2026-11-25T00:31:00Z

- Added a **Time / Fare** fairness toggle with clock/coins icons. Time keeps the existing filter and ranking; Fare keeps the 60-minute budget, drops the time-disparity filter, and ranks the top 300 time-feasible cells by `maxFare + fareGap`, with a HK$1 floor on the percentage. Each metric stores its own tolerance and share-link value.
- Replaced the linear tolerance slider with a logarithmic position model: 0%, 1–300%, then Unlimited. `#tolerance.value` is now a position; settings/share links keep the fraction. `travelTolerance()` no longer snaps to 5%.
- Reworked the heat palette to dark maroon → red → orange → yellow, raised fill opacity, and made dark mean *more fair* for both metrics. The legend text switches between travel time and fares.
- Updated the desktop Parameters panel, mobile Plan, all 15 catalogues (184 keys), tests, README and DESIGN. Added `tests/fairness.spec.js` and a shared slider-position helper; the suite now has 126 tests.
- `npm run lint` is clean; `CI=true npm test` passes 126/126 twice. SW cache is `zg852-v54`. Commit, push, CI deploy and live verification are next.

## 2026-11-24T14:43:00Z

- Made the red-area interest tooltip a fixed 240 px wide on desktop and 280 px on phones, with the title allowed to wrap. `positionTooltip` now clamps against the tooltip’s real width and height after it becomes visible, so long place names no longer resize or push the panel.
- The FEHD place list is still removed; the tooltip contains only the hovered place, `Area interest fit`, and the six bars.
- `CI=true npm test` passes 122/122; SW cache is `zg852-v53`. Commit, push, deploy and live verification are next.

## 2026-11-24T12:31:00Z

- Removed the dataset place list from the map interest tooltip entirely. The tooltip now shows only the hovered place name, the `Area interest fit` subtitle, and the six category bars; no `(fehd_rl)` suffixes or restaurant dumps remain.
- `CI=true npm test` still passes 122/122; SW cache bumped to `zg852-v52`. Commit, push, deploy and live verification are next.

## 2026-11-24T12:25:00Z

- Restored per-person route colours: walk/MTR/bus keep their dotted/solid/dashed styles, but each person now keeps their own accent colour (orange vs teal) instead of every line being red.
- Map tooltips now lead with the place under the cursor (`cell.label`, falling back to a nearby POI or district), with `Area interest fit` as the subtitle; POI names have their dataset suffixes stripped.
- Added a `mobileResultsEmpty` fallback on every Results entry so the “No fair areas yet / Plan a meet” state cannot disappear and leave a blank screen.
- Added mobile transitions: screen fade/slide on tab switches, route-card slide in/out, detail fade, toast/pin/key animations, with `prefers-reduced-motion` support. Icons were reduced (18 px tabs, 11 px header, 13 px card/chip) and Trip settings gained a 20 px separator above it. Vector avoid/off/prefer labels now align to the slider column instead of the whole row.
- Fixed the desktop Find button sizing: it was shrinking to 16 px after a search because it was a shrinkable flex item. `flex:none` keeps it at 36 px; the desktop beta panel now caps at `100dvh - 500px` so results remain visible.
- `CI=true npm test` passes 122/122 with two workers; `npm run lint` passes. SW cache bumped to `zg852-v51`. Commit, push, CI and live verification are next.

## 2026-11-24T11:51:00Z

- Pushed polish commit `d47846e`; CI run `45387232894` passed the test job and the Cloudflare deploy job. Live is now SW `zg852-v50`.
- Live mobile at 393×664 shows `就腳 zau6 goek3` plus “Find a fair place to meet”, a visible **Trip settings** shortcut, and a 189 px collapsed route card with a 44 px **Routes** button. Expanding it caps at 332 px and leaves the map zoom/recenter/attribution above the card.
- The Map key is a 40 px tap target above attribution, and Fair areas reads `7 areas` without the stray full stop.
- CI history reviewed: the red runs were real failures at specific commits, including the beta/Parameters overflow at `852ae1c`; that is fixed by the desktop max-height. The suite passed 122/122 twice locally with `CI=true` and two workers, and the latest run is green.
- No further source changes are pending after the deploy.

## 2026-11-24T11:46:00Z

- Polished the deployed mobile flow. The phone header now shows `就腳 zau6 goek3` plus “Find a fair place to meet” (`app.tagline`, all 15 locales); the full subtitle and tagline swap correctly on desktop, and the jyutping/tagline shrink at 320–360 px.
- The Map route card now opens collapsed at ~189 px with **Routes** and expands to 50dvh; route legs, interest ratings, and the fare note are hidden until expanded. Leaflet zoom, recenter, and attribution follow the real card height via `--route-card-h`, so they stay clear of both the collapsed and expanded card. The Map key is a 40 px tap target above attribution.
- Plan now has a visible **Trip settings** shortcut in the people header that scrolls to and focuses the settings heading. Results counts dropped the trailing period (`7 areas`). Pinned starts read `Pinned point · district`.
- Added a collapsed/expanded route-card regression, a header/settings-shortcut regression, and tightened the heat-tap test. `npm run lint` is clean; `CI=true npm test` passes 122/122 twice with the new two-worker CI setting.
- SW cache is now `zg852-v50`; i18n is 178 keys across 15 catalogues. Commit, push, CI, and live verification are next.

## 2026-11-24T10:35:00Z

- Pushed commit `8984716`; CI run `45375408078` passed the test job and the Cloudflare deploy job. Live `https://zg852.pages.dev/` now serves SW `zg852-v49`.
- Live mobile at 393×664 opens on **Plan** with no map chrome, a fixed Find fair areas button, three bottom tabs, and 3.5 full result cards after search. Tapping a result opens Map with a 292 px route card over a 552 px map; the key pill, zoom, recenter, and attribution all sit above the card.
- Live desktop at 1440×900 still shows the 360/740/340 grid, 52 px header, Beta badge, sticky Parameters, open static map key, icon-only search, and the footer. No mobile tab bar or mobile-only controls leak into desktop.
- Live screenshots are in `.playwright-mcp/live-v49-*.png`; no further source changes were made after the deploy.

## 2026-11-24T10:30:00Z

- Replaced the mobile sheet/pane model with three real destinations: **Plan**, **Fair areas**, and **Map**, driven by `data-mobile-view` and a fixed 56 px bottom tab bar. Removed the top mobile tabs, sheet handle, peek/half/full snaps, pane state, and mobile people/route flip.
- Plan now stacks People and Trip settings in one scroll with a fixed Find fair areas CTA, a mobile Beta row, and the legal links at the end. Fair areas gets the whole screen: count, scenario line, Edit, full-height cards, its own empty/loading state. Map gets the whole screen, a collapsed Map key pill, zoom/recenter above a contextual route card, and a full-screen pin-picking mode that returns to Plan.
- The route card reuses the existing detail panel, caps at 44dvh, and moves Leaflet controls/attribution above itself. Heat-cell tooltips are suppressed on mobile so they do not cover the card. Phone-map taps now fit at zoom 15 for larger cells.
- Desktop is scoped back to `DESIGN.md`: 360/340 rails, 52 px header, sticky Parameters with a desktop max-height for beta, static legend with no toggle, icon-only Find button, footer, and the people/detail flip. All new layout rules live inside `@media (max-width:1024px)`.
- Added `nav.plan`, `nav.map`, `nav.main`, `options.settings`, mobile results/empty copy, `map.close`, `map.pinHint`, and Beta on/off in all 15 catalogues plus `FALLBACK`; i18n check now covers 177 keys. Pinned starts read `Pinned point · {district}`.
- Rewrote the mobile, map, CSS, UI, state, and e2e specs for the new flow; `npm run lint` is clean and `CI=true npm test` passes 121/121. SW cache bumped to `zg852-v49`. Commit, push, CI deploy, and live verification are next.

## 2026-11-24T09:45:00Z

- Audited the live `https://zg852.pages.dev/` on an emulated iPhone 15 (393×852 DPR 3, touch, coarse pointer), plus the realistic 393×664 Safari visible area and 852×393 landscape. No source, test, or deploy changes were made; screenshots and JSON evidence are under untracked `audit/`.
- Critical: the parameters panel is a 120 px scroller (382–502 on 393×852, content 276 px) with `#go` sticky at 447–491. The tolerance slider sits at y=528, outside that window until you scroll; `#go` covers the bottom 14 px of the mode chips and the top 13 px of the headway row, so taps near those edges run Search instead of the control. The error banner (e.g. “Add at least two people…” at y=662–698) is below the panel’s clipped viewport at scrollTop 0 and is invisible; the search simply appears dead.
- Critical: after any search (which auto-selects a result), the first tap on the People tab turns the tab red and changes the header to “People and start places” but leaves the route detail face visible, with the start inputs at zero size. A second tap finally shows the form. Reproduced three times.
- High: at 393×664 the sheet starts at y=260, the nav covers 64–118 and the map key 68–150, leaving about 110 px of unobstructed map (23.5% of the screen is tappable map). In landscape 852×393 only 14.5% is map, and the results scroller is 60 px tall for 7 rows of 125 px. The map-key panel overlaps the nav by 50 px, and the pin banner overlaps the key by 24 px.
- High: with a 552 px visual viewport (like the iPhone keyboard), the autocomplete list runs 461–669, hiding the last two of four suggestions below the viewport; the page cannot scroll. Route detail at half sheet is a 289 px scroller for 648 px of content, so the fare note (y=937) is initially off-screen.
- Medium: “People and start places” truncates at 393 px (144 px content in 120 px), as does German; the primary action is a bare magnifier with no visible label or touch tooltip, and the empty state shows two stacked magnifier-only search buttons. Sheet handle reports `aria-expanded=true` at half; 125–386 map cells are individually tabbable; the locale select is 14 px; live lacks a manifest and apple-touch-icon. Inputs are 16 px, tap targets mostly ≥44 px, no horizontal overflow, and the core search/heat/pin flows work.
- During the audit another session was editing `src/` and using the shared Playwright MCP browser, so I re-verified every key metric in an isolated Playwright process against the live origin. The working tree now contains uncommitted mobile fixes (options toggle, mobile error toast, visible go text, collapsed map key, manifest/apple-touch-icon, roving map tab stop); I did not modify or deploy them.

## 2026-11-24T09:21:04Z

- Audited the live `https://zg852.pages.dev/` with the Playwright MCP at 1440×900, 393×852, 390×844, 360×800, 320×568, 414×896, 768×1024, and 844×390. No source, test, or deploy changes were made; screenshots are untracked local audit artifacts.
- Core flow works: cold DOM 274 ms, data ready 2.28 s, 2-person search 0.95 s, 7 results with fares/routes, auto-recompute on start/mode/tolerance changes, pin placement, saved people, share-link copy, offline reload + routing via SW `zg852-v47`, and graceful Photon-failure fallback to local stops. No app exceptions; only WebGL performance warnings.
- Mobile blocker: `.options-panel` is capped at 120 px with a sticky `#go`; `go` overlaps the headway row at every tested portrait width (320–768), and `#error` lands at y=662 inside that scroller, so failed-search and validation messages are invisible on mobile. The mobile tabs also truncate (“People and start …” at 393 px; “People and s…” at 320 px).
- Other verified issues: primary “Find fair areas” controls are icon-only (magnifier, hover tooltip only); the map has 600 tabbable `role=button` meeting-area paths; the legend shows brown-dotted walk / red-solid MTR / red-dashed bus but the route draws orange and teal; fair-area cells cover Victoria Harbour and look blocky; share links restore inputs but not the results/selected meeting point; Beta squeezes the desktop results section to 82 px; the /privacy, /terms, /credits, /process and 404 pages use a dark green-on-black theme unlike the light app; “1 people”; Cheung Chau gets “No areas fit this tolerance” despite both modes on; and “Fare HK$0”/unlabeled route totals need clearer wording.
- No missing i18n keys, but `map.fairArea`, `results.noFit*`, `error.noNearby`/`error.noReach`, and default person names remain English in all locales. The site has strong CSP/frame/permissions headers, no name-field XSS, ≥44 px mobile tap targets, and a visible 2 px focus outline on most controls; it lacks a web app manifest and apple-touch-icon.

## 2026-11-24T09:08:26Z

- Pushed commit `4f940c7`; CI run `45361731268` passed the 116-test job and the Cloudflare deploy job.
- Live verification at `https://zg852.pages.dev/` confirms SW `zg852-v47`, a `lucide-bookmark` mask on the saved-people button, and a visible pinned-point tooltip. All six tooltip fills now have real layout boxes (about 142, 139, 131, 114, 104, and 139 px wide at 5 px high), and the screenshot shows the red bars and bookmark icon correctly.
- Only untracked audit screenshots remain outside version control; no application regressions found.

## 2026-11-24T09:04:19Z

- Rechecked CI for `58a65f0`: run `45359353679` passed both the 115-test job and the Cloudflare deploy job, so the deterministic service-worker fix is live as `zg852-v46`.
- Reproduced the two new live reports with Playwright on `https://zg852.pages.dev/`. The pinned-point tooltip contained the title, all six category labels, and 100/98/92/80/73/98 ratings, but every bar looked empty because `.tooltip-fill` was an inline `<i>` with no `display:block`, so its width and height were ignored. The saved-people button used Lucide `users.svg`, not a bookmark.
- Fixed `.tooltip-fill` with `display:block`, replaced the header library icon with `bookmark.svg`, and added regressions for visible tooltip fill boxes and the bookmark mask. Bumped the service-worker cache to `zg852-v47` and synced `tests/audit-sw.spec.js`.
- `npm run lint` passes and the full CI-mode Playwright suite passes 116/116. These newest fixes are uncommitted; deploy and live re-verification are next.

## 2026-11-24T08:45:33Z

- CI run `45356656564` failed at `npm test` on `tests/map-fixes.spec.js` near-tied travel times; the same test passed locally without `CI=true` and passed on immediate reruns, so I reproduced and instrumented the flake.
- Root cause: the production service worker installs with `skipWaiting()`/`clients.claim()` and can take over the page mid-test. `page.route()` does not intercept service-worker requests, so later same-origin fetches (`data/network.json`, `data/hkbus.json`) sometimes loaded real data while `data/nodes.json` used the four-node synthetic stub, producing `TypeError: Cannot read properties of undefined (reading 'push')` and `data-net="error"`.
- Fixed the test deterministically: `tests/map-fixes.spec.js` now sets `test.use({ serviceWorkers: 'block' })` and serves all synthetic data through one wildcard `**/data/*.json` route. Twelve consecutive `CI=true` runs of the previously flaky test passed.
- Full-suite verification, commit, push, and live deployment are pending; the earlier push did not deploy because its CI test job failed.

## 2026-11-24T08:26:32Z

- Integrated verification found one regression: the adaptive deck placed the first start field below the 300px keyboard zone on a 360×640 phone. Fixed it in `src/js/ui.js` by snapping the sheet to `full` and scrolling the focused start field into view, and retargeted the e2e assertion to verify that focus behaviour.
- `npm run lint` is clean (15 catalogues, 160 keys each, 108 literal keys verified). The full Playwright suite now passes 115/115 against built `public/`; the earlier run was 114 passed with only the keyboard-zone assertion failing.
- All fix-round changes remain uncommitted and unpushed; next steps are final diff review, commit, push, CI/deploy verification, and live-site checks.

## 2026-11-24T08:14:40Z

- Map/engine workstream reported complete: adaptive deck now covers narrow fine-pointer viewports, selection persists and clears stale point banners, heat-cell focus tooltips work, recenter includes selected cells, route legs retranslate, meeting-suitability breaks near ties, and typed-origin validation is wired from `engine.compute()`. Reviewed diffs; the main integration dependency is `hasPendingOrigins()`/`search.selectSuggestion` from the remaining UI stream.
- Seven deterministic regression tests were added in `tests/map-fixes.spec.js`.

## 2026-11-24T08:09:46Z

- CI workstream reported complete: mobile heat/point taps now wait for the full search and poll the sheet transition; result-row tests expect listitem wrappers around native buttons; CI gained concurrency cancellation, timeouts, `CI=true`, and one retry; `tests/ci-workflow.spec.js` was added. Reviewed diffs; changes are consistent with the pending UI wrapper fix.
- Still waiting on UI/autocomplete/i18n and map/engine/routing streams.

## 2026-11-24T08:09:18Z

- State workstream reported complete: one-person scenarios now persist, malformed/one-person share hashes raise inline errors, and `tests/state-fixes.spec.js` was added. Reviewed the diff; the existing `state.js` → `ui.js` import cycle is unchanged apart from adding `showError`, and `app.js` still calls `restoreSelection()` after `renderEmpty()` so the pending share error is flushed correctly.
- Still waiting on UI, map/engine, and CI streams before integration and verification.

## 2026-11-24T08:07:31Z

- Confirmed scope with user: fix all 25 findings (20 from `docs/new-audit-round2.md` plus the five live defects) and repair GitHub CI; publish by pushing/deploying after verification.
- Launched four non-overlapping workstreams: state/share persistence, UI/autocomplete/i18n/accessibility, map/engine/routing/layout, and CI/test hardening. Each owns disjoint files and adds Playwright regressions.
- Bumped service-worker cache `zg852-v45` → `zg852-v46` and synced `tests/audit-sw.spec.js`; confirmed `origin/main` is reachable and still at `a7caad2`.
- No integration run, commit, push, or deploy yet; waiting for the four streams to report before running lint/build/full suite.

## 2026-11-24T06:27:16Z

- Drove the live https://zg852.pages.dev/ with Playwright at 393×659 and 1440×900: clean first run, suggestion-click journey (Central + North Point) produced ranked areas, fares, routes and map paths; locale switch translated chrome but left route step words/stop names in English.
- Reproduced two high-severity live defects: typing "Kowloon Tong" without clicking a suggestion left the stored origin as Tsuen Wan and the search used Tsuen Wan; removing Person B, setting Central and reloading restored default Tsuen Wan/North Point (one-person state loss).
- Noted a utility limitation: top-ranked "fair areas" can be road/bus interchanges (e.g. Western Harbour Crossing Bus-Bus Interchange), which are not practical meeting spots.
- Confirmed deployment lag: live SW is `zg852-v42` and `origin/main` is `a7caad2`, while local HEAD `c67964e` is 9 commits ahead at `zg852-v45`; the recent fixes are not public. Local `npm test` still passes 98/98 and lint/i18n passes.
- Gave an honest verdict: genuine niche utility, but not ready for unsupervised public use; beta/demo only until the two data-integrity bugs are fixed and pending commits are deployed. No application code changed; screenshot saved under ignored `.playwright-mcp/`.

## 2026-11-24T06:18:38Z

- Answered a readiness/utility judgment call: the app has a real, specific use case for choosing fair meeting points by travel time, but the fresh audit's remaining high/medium defects (typed origin ignored, one-person state loss, silent 8-person limit, late autocomplete reopening, navigation and i18n issues) mean it is suitable for a labelled beta/demo, not unsupervised public production use. No code changes were made.

## 2026-11-24T06:08:11Z

- The temporary built-output audit server on `127.0.0.1:8878` reached its 900-second timeout and stopped cleanly (SIGTERM). This does not affect the completed round-2 findings or any files; no server restart is needed unless further browser checks are requested.

## 2026-11-24T06:02:02Z

- Ran a fresh Playwright audit against built `public/` on desktop, 800×600 fine-pointer desktop, iPhone 15, coarse landscape/tablet, RTL/i18n, dialogs, share links, persistence, autocomplete and offline paths. Excluded all 20 issues from `docs/full-audit.md`; found 20 new reproducible problems.
- Wrote `docs/new-audit-round2.md` with exact repro steps and browser evidence. Highest-impact new issues: typed start-place text is ignored unless a suggestion is clicked, deleting down to one person restores both defaults on reload, the 8-person limit silently no-ops, result rows lose button semantics, late Photon responses reopen dismissed suggestions, narrow fine-pointer desktops still use the stacked layout, and the Process dialog body link navigates away from the app. Raw probe reports and screenshots are under `/tmp/opencode/`.
- No application source was changed in this audit round; only `docs/new-audit-round2.md` was added and `observations.md` updated. Local HEAD remains `c67964e` and nothing was pushed.

## 2026-11-24T05:42:33Z

- Integrated all five audit workstreams into main and resolved the two cross-stream regressions: the shared pinned-point test now waits for results before expecting the banner (matching the new pre-Search gating), and default-name detection is position-aware so a saved profile called `Person B` is not renumbered to `Person D` when added as the fourth person. `profileFromPerson()` now preserves an explicit profile name. Bumped SW cache `zg852-v44` → `zg852-v45` and synced the SW test.
- Committed `docs/full-audit.md` as `87e98e1` and the integration fixes as `c67964e`. Final verification clean: lint/i18n (15 catalogues, 156 keys each), build with 28 precompressed assets, all 98 Playwright tests against built `public/`, and `git diff --check`. Only `observations.md` remains locally modified.

## 2026-11-24T05:36:42Z

- Merged the map workstream from `f2443cf` into main as `c0ac7ba`: fitBounds now uses separate top/bottom padding so the mobile sheet is not double-counted, recenter includes the pinned point, heat cells are keyboard-accessible with localized labels, and early Unlimited taps show an inline loading error. Integration lint and build remain clean; agent reported 74/74 tests in its worktree.

## 2026-11-24T05:33:48Z

- Merged the state/persistence workstream from `31f112b` into main as `d98d570`: startup fetches/storage are guarded with inline errors and `data-net="error"`, directory IDs/sequence and deliberate empty directories persist, shared scenarios and selection survive hash cleanup, and default names no longer freeze English literals. Integration lint and build pass with 28 precompressed assets.

## 2026-11-24T05:32:47Z

- Merged the UI/i18n workstream from `01ea4e8` into main as `a82ca39`: pin mode clears on person removal, recomputes no longer force the Results pane, locale switches preserve active search state, renames refresh result/step labels, result/directory rows gain listitem semantics, and the Unlimited hint is gated on a solved/completed search. Updated `tests/e2e.spec.js` and committed `2d08c68` so the old test now expects the hint only after Search.

## 2026-11-24T05:28:02Z

- Merged the service-worker/payload workstream from worktree commit `3c3a3ee` into main as `5061828`: normalized cache keys ignore query strings (fixes offline map worker), only OK same-origin responses are cached, build now emits deterministic `.gz` variants with `_headers` rules, cache bumped to `zg852-v44`, and `tests/audit-sw.spec.js` added. Agent reported lint/build plus targeted SW and production-smoke specs passing; raw payload on hosts without compression remains a deployment limitation.

## 2026-11-24T05:23:59Z

- User confirmed “these as well” meant all 20 audit findings, not a missing attachment. Committed the unbounded pinned-point tooltip fix as `7da9270` after lint, build and 71/71 Playwright tests passed.
- Created five isolated worktrees and dispatched non-overlapping fix streams: state persistence (issues 2–5, 19), UI/i18n (10–13, 17–19), map fitting/access (1, 17, unbounded safety), responsive CSS (6–9, 14), and service worker/payload (15, 16, 20). Each stream owns disjoint files, adds its own regression spec, runs lint/build, and commits locally for later merge.

## 2026-11-24T04:56:39Z

- Finished the full PC/mobile qualitative audit against built `public/` via Playwright MCP (1440×900 desktop, iPhone 15 393×659, 852×393 landscape, 768×1024 coarse tablet, 320×568) plus read-only source review. Wrote `docs/full-audit.md` with 20 prioritized very-bad issues and concrete reproduction/evidence; no application code was changed.
- Live-confirmed the strongest findings: mobile fitBounds double-counts the sheet and hides routes; blocked `nodes.json` or throwing `localStorage.setItem` blanks the app with no inline error; saved-people IDs collide after reload causing wrong-record edit/delete; deleting all saved people resurrects them on reload; shared scenarios vanish on reload in a fresh context; removing a pinned person leaves pin mode stuck; mobile recomputes force the Results pane; locale switching wipes place queries/focus and leaves default Person A/B names; renaming a person leaves stale result/step text; Unlimited mode advertises map taps that do nothing before Search.
- Recalled prior live evidence for desktop footer overlap, RTL horizontal overflow, landscape/tablet stacked fallback, tiny mobile results sheet, offline worker errors, hidden mobile attribution/legend, inaccessible heat cells/list semantics, and the ~10MB uncompressed asset payload. Diagnostics export, legal dialogs, clipboard share, basic autocomplete, and offline data/search mostly worked and were excluded from the top 20.
- Reconciled two read-only static audit reports; their file:line root causes (especially `src/js/map.js:126-132`, `src/js/state.js:67-74,112-124`, `src/js/ui.js:232`, `static/sw.js:8-10`) were folded into the durable audit note. Working tree now contains `observations.md` and the new `docs/full-audit.md` only.

## 2026-11-24T04:51:41Z

- Ran a read-only static audit of `src/`, `static/`, `scripts/`, config and data flows at `a7caad2`; no app code, tests, config or assets changed and no Playwright was used. Highest-severity findings with exact evidence: mobile fitBounds double-counts the sheet in both padding axes (`src/js/map.js:126-132`); shared scenarios are stripped from the URL but never persisted (`src/app.js:25`, `src/js/state.js:112-124`); deleting all saved profiles is undone on reload (`src/js/state.js:67-74`); `directorySeq` is not restored so new profiles collide with persisted `d1`/`d2` ids (`src/js/store.js:5`, `src/js/state.js:41-42,67-74`); removing a pinned person leaves pin mode stuck (`src/js/ui.js:232`); unguarded init fetches and localStorage writes leave a blank app (`src/app.js:18,88`, `src/js/data.js:19,42`, `src/js/state.js:34-39,65`); shared pinned-point selections are never restored (`src/js/map.js:209-219`, `src/js/state.js:86-88`); Unlimited taps do nothing before the first Search (`src/js/map.js:82-86,294-295`).
- Medium findings: locale switches destroy in-progress input/focus (`src/js/i18n.js:101`, `src/js/ui.js:242-247`); Photon cache ignores locale (`src/js/search.js:48-55,69`); renaming a person does not refresh result rows (`src/js/ui.js:214`); mobile recomputes force the Results pane (`src/js/ui.js:107`); autocomplete never updates `aria-selected` and short ASCII edits leave stale requests (`src/js/ui.js:150-163,221-228`); service worker caches non-OK responses (`static/sw.js:8-10`); `role="list"` containers have no listitem children (`src/index.html:192,220`); invalid share hashes and library filters persist (`src/js/state.js:105-116`, `src/js/ui.js:355-358`). Reported as a prioritized list to the parent session.

## 2026-11-24T04:48:28Z

- Completed the read-only audit at `a7caad2` against built `public/` output, with short Playwright probes only (no builds/test suite). Confirmed high-severity failures: mobile route fitting double-counts the bottom sheet and puts selected points off-screen; deleting all saved people is undone on reload; reloaded saved profiles reuse `d1`/`d2` IDs so edit/delete hits the wrong profile; removing a pinned person leaves pin mode stuck; pin mode is unusable in Unlimited before Search; shared scenarios disappear on reload once the hash is consumed; and init failures leave a blank app with no inline error.
- Also confirmed medium-severity UX/i18n/state issues: mobile recomputes force the Results pane; locale switching destroys an in-progress place query and focus; Photon results are cached by query only, so locale changes reuse old-language labels; renaming a person does not refresh existing result/route text; library search filters persist across reopening; invalid share hashes are not cleared; suggestion options never update `aria-selected`; service-worker fetch caching stores non-OK responses; and unguarded localStorage writes can break startup/locale changes. No app source, config, tests, or static assets were changed.

## 2026-11-24T04:28:17Z

- Confirmed the final mobile command-deck work is pushed as `39466d5` (`feat: adaptive mobile command deck for phones`) and the working tree is clean. The implementation adds the iPhone 15 audit, mobile-only bottom sheet/navigation, magnetic heat-cell selection, 44px touch targets, safe-area handling, mobile Playwright coverage, and a desktop guard test; lint, i18n checks, 71/71 tests, build and diff checks all passed.

## 2026-11-24T04:27:53Z

- Committed the mobile command-deck work as `1091919` (`feat: adaptive mobile command deck for phones`) and pushed it to `origin/main`. Working tree is clean.

## 2026-11-24T04:27:27Z

- Installed the Playwright MCP project-locally via `opencode mcp add playwright` (`opencode.json`) and confirmed it connected. Installed the WebKit browser binary too; the live audit used Chromium with the iPhone 15 descriptor because that was the running MCP session and the existing suite uses Chromium.
- Audited the built `public/` output on a 393×659 CSS / 393×852 screen iPhone 15 viewport. Recorded the findings in `docs/mobile-audit.md`: a 1,342px stacked page in a 547px scroller, sticky footer overlapping parameters and results, a tiny 240px map that scrolls off-screen, route detail overflowing the map because `flip-in` was never removed, 4px heat cells, hover-only tooltips, 35/54 sub-44px controls, 14px inputs that trigger iOS zoom, no safe-area handling and a click-blocking unbounded hint.
- Implemented an adaptive command deck for coarse-pointer phones: the map is now the full-height base layer and the two existing sidebars become one bottom sheet with People / Areas / Route panes, three snap points, a draggable handle and a mobile nav. Desktop CSS/JS behavior is gated off by `@media (max-width:480px) and (pointer:coarse)`.
- Added magnetic heat-cell selection: taps within 56px of a heat-cell centre select the cell and show the six-bar tooltip immediately. Selection fitting now reserves padding for the nav and sheet. Fixed the stale `flip-in` class so route detail no longer collapses its grid row, and made beta preference sliders scroll inside the sheet instead of hiding results/legal links.
- Normalized mobile controls to 44px minimum, text inputs to 16px, added safe-area padding, compacted the options grid, made the unbounded hint pointer-transparent, hid low-value map legend/attribution on phones and bumped service-worker cache `zg852-v41` → `zg852-v42`.
- Added five iPhone 15 Playwright tests plus a desktop guard test. Verification clean: `npm run lint` (156 keys × 15 catalogues), `npm test` 71/71, `npm run build`, `git diff --check`. Changes are staged/committed next.

## 2026-11-24T04:00:07Z

- Made the POI index load unconditionally at startup instead of only when beta vectors are enabled, and stopped `applyBetaFeatures()` from clearing it. Interest ratings are therefore available in bounded and unbounded modes; beta still only controls the preference sliders and their ranking effect.
- Fixed the bounded-mode heat-cell tooltip. It now always renders “Area interest fit” with six category-label + filled-bar rows, no scores and no counts, instead of the near-empty title-only tooltip.
- Converted the rightbar interest panel into a native `<details>` accordion with an “Interest ratings” summary. Removed the overall `/100`, per-category `/100`, counts, scale note, and preference sentence; the panel now contains only category labels and bars.
- Unbounded pinned-point results now compute `fit`/`vector`/`count`/`ratings`/`rating` from the POI cell key of the nearest transit node, so the interest accordion also appears for pinned points. Removed the old `betaVectorsEnabled() && !r.point` gate.
- Removed the unused `vector.ratingScale`, `vector.overall`, and `vector.rating` keys from FALLBACK and all 15 catalogues (156 keys). Bumped service-worker cache `zg852-v40` → `zg852-v41`.
- Verification clean: `npm run lint` (156 keys × 15 catalogues, 106 literal keys), `npm test` 65/65, `npm run build`, `git diff --check`. Changes are in the working tree but not yet committed.

## 2026-11-23T17:09:40Z

- Replaced the literal “Diagnostics beta” footer text with a muted download icon button in `.legal-links` after Process. It is hidden by default and only shown by `applyBetaFeatures()` when beta vectors are on; accessible label/tooltip remain, and the unused `diag.beta` key was removed from FALLBACK and all 15 catalogues (159 keys).
- Reworked the beta map tooltip: it now shows only the category label plus a filled normalized bar for each of the six interests. Removed the per-category `/100` values, counts, and overall numeric score from the tooltip; the bars are still set from the existing 0..1 log-normalised POI values.
- Fixed the pinned-point route display. `describe()` now merges adjacent walk legs before building legs/fares, so a walk-only route to a pin shows one continuous walk instead of “Walk 6 min” followed by “Walk 2 min to Pinned point”. Total journey time and fare now render together in one `.route-meta` line per person instead of on separate rows.
- Preserved the earlier fixes: one-line tolerance explanation, no headway help text, sticky footer, per-category interest ratings in the detail panel, full MTR names, integer minutes, search flipping to detail, i18n parity, and no raw keys.
- Bumped service-worker cache `zg852-v39` → `zg852-v40`. Verification clean: `npm run lint` (159 keys × 15 catalogues, 106 literal keys), `npm test` 65/65, `npm run build`, `git diff --check`. Changes are in the working tree but not yet committed.

## 2026-11-23T16:57:47Z

- Corrected the previous misread: diagnostics is now a muted text button beside Process in the rightbar footer with a small `beta` superscript, and its status output lives in the footer. Removed `data-i18n` from the button element because the i18n pass replaced its child markup and hid the beta tag.
- Replaced the long tolerance paragraph with one sentence: “How much longer the slowest trip may be than the fastest, as a percentage.” in FALLBACK and all 15 catalogues.
- Built the missing interest-rating UI the user expected. `src/js/vectors.js` now exposes `categoryRating()`, `cellRatings()`, `overallRating()`, and `ratingText()` over the existing per-category log-normalised 0..1 POI values. `cellToResult()` carries `ratings` and `rating` into results and diagnostics.
- Interest ratings now appear in two places when beta vectors are on: the selected-area detail panel has an “Interest ratings” card with an overall `/100` score plus six category rows (label, count, bar, `/100` value), and the delayed map tooltip shows the same normalized ratings per category with the overall score/preference. Added four localized keys across all catalogues (160 keys total).
- Added coverage for the beta tag placement, one-line tolerance copy, six detail rating rows, overall rating format, and tooltip ratings. Fixed a CSP regression by setting bar widths via JS after insertion instead of inline `style` attributes.
- Verification clean: `npm run lint` (160 keys × 15 catalogues, 107 literal keys), `npm test` 65/65, `npm run build`, `git diff --check`. Bumped service-worker cache `v38` → `v39`. Changes are in the working tree but not yet committed.

## 2026-11-23T16:48:07Z

- User was unhappy with the prior terse summary; clarified the exact changes made in `7d862b5`: icon-only diagnostics button beside the tolerance label, headway help removed, tolerance label replaced by the 300%/unlimited explanation, sticky rightbar footer restored, plus i18n cleanup and SW cache bump.

## 2026-11-23T16:45:11Z

- Committed and pushed the Parameters/footer fixes as `7d862b5` (`fix: tighten parameters copy and restore sticky footer`); `origin/main` is current and the working tree is clean.

## 2026-11-23T16:44:50Z

- Reworked the Parameters block from user feedback: removed the headway help sentence entirely, moved the 300%/unlimited explanation into the tolerance label itself, and deleted the now-duplicated `options.headwayHelp` and `options.toleranceHelp` keys from FALLBACK and all 15 catalogues (155 keys).
- Turned Download diagnostics into a tiny 22×18 icon-only button beside the tolerance label/value, using a muted Lucide download icon that only gains accent color on hover/focus; tooltip and live status remain for accessibility.
- Restored a sticky rightbar footer with `position: sticky; bottom: -16px`, a solid surface background, and matching padding/margins so it stays visible while results scroll. Added a CSS assertion to the sticky-layout test.
- Bumped service-worker cache `zg852-v36` → `zg852-v37` and updated DESIGN.md. Verification clean: `npm run lint` (155 keys × 15 catalogues, 106 literal keys), `npm test` 64/64, `npm run build`, `git diff --check`. Changes are in the working tree but not yet committed.

## 2026-11-23T16:40:05Z

- Confirmed `origin/main` points at `d86425c`, with `73f6fa2` immediately behind it and a clean working tree.

## 2026-11-23T16:16:30Z

- Removed two accidental `chi_tra.traineddata` / `eng.traineddata` files that the temporary Tesseract.js OCR run cached in the repo root and that were included in `73f6fa2`; these are tooling artifacts, not app assets.

## 2026-11-23T16:15:57Z

- User reported the social thumbnail still showed "Zak Geok". Confirmed the text was baked into `static/og-image.png` (OCR found title at x504–816, y306–359 and stale subtitle "Fair Hong Kong meeting points by travel time and cost."), not present in HTML or i18n.
- Image-generation service failed with `Invalid credential`, so edited the PNG directly with PIL after locating exact text bounds via Tesseract.js OCR. Replaced the dark-panel text block with title `就腳 zau6 goek3` and subtitle `Find the most convenient meeting point / for everyone`, preserving the 1200×630 size, dark background, red left panel and all untouched pixels.
- Added `?v=2` to the `og:image` and `twitter:image` URLs in all five HTML pages so social crawlers that cached the old thumbnail fetch the new one; added regression assertions to the brand and legal-page tests.
- Bumped service-worker cache `zg852-v35` → `zg852-v36` because the cached OG image changed.
- Verified post-edit OCR no longer finds "Zak Geok"; `static/og-image.png` and built `public/og-image.png` have identical SHA-256. `npm run lint`, `npm test` 64/64, and `git diff --check` all pass. Changes are in the working tree but not yet committed.

## 2026-11-23T15:50:06Z

- Committed the next-round feature set as `1c57238` (`feat: add ride diagnostics, free-point picking and transit link details`, 35 files) and pushed to `origin/main`; working tree clean.

## 2026-11-23T15:49:27Z

- Implemented the full next-round feature set on top of `cfd22f5`: ride chips now render `from → to` with a red U+2192 arrow and wrap naturally; MTR legs carry a per-line colored dot via CSS `data-line` selectors; bus route numbers link to hkbus.app; the tolerance slider runs 5%–300% with 300% still using the normal filter and one extra 305% "Unlimited" stop that hides the heatmap and lets the user click any map point; pinned points route to the nearest reachable stop plus a localized final walk leg and have an explicit Clear button; a Download diagnostics control exports a timestamped JSON snapshot and copies the same text to the clipboard.
- Generated `static/data/hkbus.json` from the public hk-bus-crawling route list with `scripts/build_hkbus_urls.py`; all 2,822 bus lines mapped, 65 fullwidth-slash slugs fall back to `/en/search` because hkbus.app publishes but 404s those pages. A 50-link random sample returned 48 HTTP 200 and only the two known fullwidth-slash failures before the fallback was applied.
- Added config helpers/constants for tolerance normalization, unbounded mode, MTR line colors and the hkbus fallback; wired shared state so saved/shared tolerances above 50% are no longer clamped and free-point selection can be shared; added `src/js/diagnostics.js` with settings, people, solve key, hotspots, selected area and all route leg detail.
- Added 12 localized keys across FALLBACK and all 15 catalogs (157 keys total), including tolerance help/unlimited labels, pinned-point copy, bus-link tooltip, diagnostics status text and `route.walkTo`; no raw i18n keys leak.
- Bumped service-worker cache `zg852-v34` → `zg852-v35`, added `data/hkbus.json` to the precache list and to `scripts/finalize.mjs` deployed-data allowlist.
- Extended Playwright coverage for arrow color/wrapping, MTR dots, hkbus links, the 5%/300%/Unlimited slider flow and free-pick clear, diagnostics download+clipboard, catalog parity and hkbus precache. Fixed one UX gap found by tests: the final walk to a pinned point now says "Walk N min to Pinned point" instead of a generic walk label.
- Verification clean: `npm run lint` (157 keys × 15 catalogs, 108 literal keys), `npm test` 64/64 passed against built `public/`, `git diff --check`. Changes are staged in the working tree but not yet committed.

## 2026-11-23T14:20:38Z

- Committed the full Parameters/settings change set as `cfd22f5` (`feat: rename options to parameters and simplify trip settings`, 36 files) and pushed to `origin/main`; working tree clean.

## 2026-11-23T14:20:13Z

- Tests/docs subagent finished: locale and add/remove-person tests now account for search revealing the detail face; all face/swap assumptions audited. Docs updated newest-first in DESIGN.md, README.md, process.html, PRIVACY.md and privacy.html.
- Fixed one flaky assertion in the new headway-persistence test: it waited to observe a transient "Working" label, which the debounced recompute can skip; replaced with an explicit `#go` search as the deterministic sync point.
- Final verification clean: `npm run lint` (145 keys × 15 catalogs, 99 literal keys), `npm test` 62/62 passed against built `public/`, `git diff --check`. Ready to commit and push.

## 2026-11-23T14:17:57Z

- Reviewed all four completed subagent diffs: engine/state search reveal and `includeHeadway` solveKey, routing fare-mode removal and interchange gating, UI Parameters/headway/arrow changes, and i18n (145 keys, Unicode arrow in every catalog). No stale `fairnessMetric`/`fareTimes`/Get on/Get off references remain outside the still-editing tests.
- Confirmed full MTR names come from `line.n` (e.g. "Tuen Ma Line") and bus chips still show route numbers; leg chips use `route.stops` with `→`.
- Bumped service-worker cache `zg852-v33` → `zg852-v34` because index.html, CSS and all i18n catalogs changed. `finalize.mjs` patch token is unaffected.
- Flagged one stale test assumption to the tests/docs agent: the locale test clicked `#swapFace` after `#go` expecting the people face, but search now reveals detail first. Docs review otherwise clean.

## 2026-11-23T14:14:57Z

- UI/DOM/CSS subagent completed the Options→Parameters, fairness removal, headway control, saved-people summary removal, arrow leg chips, time-only result/detail text, and sticky-rightbar gap contract in the four owned files (`src/index.html`, `src/js/ui.js`, `src/js/map.js`, `src/styles.css`) only.
- Exact DOM changes: rightbar aside aria-label is now "Parameters and results" and the `options.title` fallback text is "Parameters" (key unchanged); the `.fairness-section` block was replaced by `.headway-section` with `#includeHeadway` checkbox plus `.headway-help` note after the mode chips; `#saveSummary` was deleted. `ui.js` now wires `#includeHeadway` in `updateSettingsLabels()/applySettingsToDom()/readSettingsFromDom()`, no longer exports `updateSaveSummary()` or its `refreshMeta()` call, dropped the `money` import and all `fairnessMetric` reads/writes, and renders plain `results.spread`/`results.longest`. `map.js` legChip() renders one `.leg-stops` span with `route.stops` ("from → to"), keeps full line names/fare/wait spans, and `renderSelection()` uses time-only `#detailSub`; `money` import retained for leg fares.
- Follow-up integrated: `buildResultFromCell()` now calls `prepareRoutes(cellToResult(cell),active)` with no third metric arg; grep confirmed zero `fairnessMetric`, `.fares`, fairness/save-summary selectors or Get on/Get off markup in the owned files, and no stale `money` import in `ui.js`.
- CSS: `.side-right{padding-top:0}` with `.side-right::before{margin-top:12px}` (reset to 0 on mobile) and `.options-panel{padding:12px 0}` (reset `padding-top:0` on mobile) so the sticky panel sits flush at the scrollport top on desktop with no mobile gap; removed fairness/focus/save-summary rules, added compact `.headway-section`, `.toggle-row` (+ checkbox alignment/accent) and `.headway-help` rules, and folded the old `.leg-board/.leg-alight` wrapping into `.leg-stops`.
- `npx eslint src/js/ui.js src/js/map.js` passed with no output; `npm test` deliberately not run and nothing committed.

## 2026-11-23T14:13:54Z

- Routing subagent completed the fare-mode removal and `includeHeadway` contract in `src/js/routing.js` only: `solve(sources,mask,maxTime=180)` has no `mode`/`fareMode`/`arrival`/`fare` path and charges `w + (include && line===BOARDED && isNum(info.h) ? info.h : 0)` on boarding; the `fareTimes` export is deleted while `bestTimes`, `walkTimes` and all other exports remain.
- `buildCells(grids,tolerance,budget)` is time-only again (no `metric`/`fareGrids`/`cell.fares`), `cellToResult()` no longer returns `fares`, `describe(sol,origin,target,walkMinutes=WALK_TOLERANCE_DEFAULT)` and `prepareRoutes(result,active=store.activePeople)` lost their `metric` args and sort time-then-fare, and a new ride leg's `interchangeWait` is 0 unless `store.settings.includeHeadway!==false`. `rideLegText()`/`interchangeWaitText()` wording and full MTR line names are untouched; `routeFares()`/`fareMarkup()` still provide per-route fare estimates.
- `npx eslint src/js/routing.js` and an ESM `node --check` pass. Full `npm run lint` still reports cross-agent errors in `engine.js` (`fareTimes` use, unused `setSidebarFace`) and `ui.js` (undefined `money`) — the owning agents must remove those. No commit; `npm test` deliberately not run per contract.

## 2026-11-23T14:12:42Z

- User requested eight changes: replace Get on/Get off with a "Start → End" Unicode-arrow display using full line names; make Search flip the leftbar to route detail; add a parameter controlling inclusion of average headway; remove "Travel Priority"; fix the rightbar scroll gap above the sticky panel; rename Options to Parameters; remove the "N saved: …" summary.
- Clarified two ambiguities with the user: "Travel Priority" means the global Fairness metric (Time/Fare) control, which is to be removed entirely (time-only ranking); and Search SHOULD autoswap the leftbar to detail.
- Found the old per-person label was literally "Travel priority" (`people.focusLabel`) and is already gone from source/catalogs/build; the new global Time/Fare toggle was the lookalike being objected to.
- Launched five subagents with disjoint ownership: settings/state/engine/search reveal, routing simplification, UI/DOM/CSS (including sticky-scroll fix), i18n key cleanup/rename, and tests/docs.

## 2026-11-23T13:53:35Z

- Integrated the interchange-wait refinement from all five subagents: GTFS data now exports `w` (fixed boarding penalty) and `h` (capped duration-weighted half-headway); the solver uses a FRESH/BOARDED foot-state bit so `h` is charged only at interchanges; ride legs carry `interchangeWait` and show a whole-minute "Interchange wait N min" note in chips, steps and tooltips; SW cache is `zg852-v33`.
- Fixed one stale assertion: removing first-boarding headway makes the default scenario favour buses, so the default test no longer requires rail chips; full MTR names remain covered by the dedicated rail and fairness tests.
- Verification clean: `npm run lint` (151 keys × 15 catalogs), `npm test` 61/61 passed against built `public/`, and `git diff --check`. Ready to commit and push.

## 2026-11-23T13:49:23Z

- Solver/presentation subagent completed the interchange-wait contract in `src/js/routing.js` only: state encoding is now `stride=lines.length+2`, `FRESH=-2` (offset 0, seeded sources), `BOARDED=-1` (offset 1, alighting target), lines `>=0` (offset `line+2`), `start=-1` sentinel unchanged; foot walking stays in the same state, and boarding charges `w + (line===BOARDED && isNum(info.h) ? info.h : 0)` in both time and fare-mode arrival budgets.
- `describe()` now enumerates final states from `-2`, decodes `line=(st%stride)-2`, marks each new ride leg with `interchangeWait` when the previous chain state is a boarded foot state (`pst!==start && pst%stride===1`) using `info.h`, and keeps boarding time/wait only in `stepT` (no double-add). Also updated the pure-walk candidate test to `c.line===-2` because `-1` now means "on foot after riding".
- Added exported `interchangeWaitText(leg)` and used it inside `rideLegText()` for the `route.interchangeWait` note; all other exports/signatures unchanged. `walkTimes()` still uses `k%stride===0`.
- `npm run lint` passed (including 15-catalogue i18n parity). Confirmed the other agents' i18n key and `map.js` legChip import of `interchangeWaitText` are already present and compatible. No commit made; `npm test` deliberately not run.

## 2026-11-23T13:49:34Z

- UI subagent for interchange-wait display: added `interchangeWaitText` to the routing import in `src/js/map.js` and appended a `<span class="interchange-wait">` after the fare span inside `.leg-meta` in `legChip()` (ride legs only, empty when helper returns ''); left leg labels, tooltips, result rows, subtitle and reveal behaviour untouched.
- Added a compact `.interchange-wait{font-size:11px;color:var(--muted);font-weight:400}` rule to `src/styles.css` beside the `.leg-meta`/`.fare` rules; no :root or layout changes.
- `src/js/ui.js` needed no edits: it renders no route leg text (result rows only show names/times/fares), and detail steps already go through `legChip()`; tooltips are covered by `rideLegText()` in routing.js.
- Verified with `npx eslint src/js/map.js src/js/ui.js src/styles.css` (0 errors; CSS ignored by eslint config) and reviewed `git diff`; did not run `npm test` per shared-tree instruction and did not commit.

## 2026-11-23T13:48:35Z

- User refined the boarding-wait model: the half-headway should only apply when boarding at an interchange (after an earlier transit leg), because the first departure can be timed; the interchange wait must also be visibly noted.
- Designed the change: split GTFS data into `w` (fixed boarding penalty, every boarding) and `h` (capped half-headway, interchanges only); extend the solver state with a "has boarded" foot state so the extra wait is charged only after alighting; surface `leg.interchangeWait` via a new `route.interchangeWait` i18n key in leg chips, steps and tooltips; bump SW cache to v33.
- Launched five parallel subagents with disjoint ownership: GTFS data fields, solver/presentation logic, UI display, i18n key, and tests/docs.

## 2026-11-23T13:43:50Z

- Committed the full change set as `f7d97d0` ("feat: add wait-aware times, full MTR names, and trip fairness metric", 42 files) and pushed to `origin/main`; the i18n pre-commit hook ran and passed. Working tree is clean.

## 2026-11-23T13:43:18Z

- Completed integration of the timing/i18n/fairness change set: all five subagent outputs merged, double-counted boarding wait removed from describe(), rideLegText() now honours full line names, dead normFocus alias removed, and map hover routes follow the global fairness metric.
- Fixed two brittle test assertions that contradicted the new behaviour: rail chips must show full line names (not "MTR"), and a contiguous rail group books its fare on the last rail leg, so fare assertions check any leg rather than the first.
- Verification clean: `npm run lint` (including i18n key parity across 15 catalogs), `npm test` 60/60 passed against built public/, and `git diff --check`. Ready to commit and push.

## 2026-11-23T13:38:43Z

- Tests/docs subagent completed: focus tests became trip-fairness tests, catalog expectations gained the new keys, docs/process/privacy describe the new timing and fairness model.
- Routing/state subagent completed the global fairness setting, fare-grid solve, wait-aware leg construction, full-line-name propagation, and fare grid engine flow. Its self-audit found that solve() already includes boarding wait in the first ride-state stepT, so a follow-up was dispatched to remove a duplicate addition in describe().
- i18n subagent completed with corrected fare strings that no longer hardcode HK$, 150 keys in all 15 catalogs, intNum()/whole-minute formatting, and an i18n pre-commit hook; `npm run i18n:check` passes.
- Integration fixes applied: added `.fairness-label` to the options markup for the production smoke selector, and made map hover routes pass `store.settings.fairnessMetric` into prepareRoutes().

## 2026-11-23T13:37:48Z

- UI subagent completed: added the global fairness control in the sticky options panel, removed per-person focus UI/state copies, made results/detail metric-aware with whole-minute values, and switched MTR chips to full line names. Its diff preserves the existing swap/reveal and layout behavior.
- Caught an integration defect before verification: results.fareSpread/results.fareLongest strings included a literal HK$ while the UI passes money() values that already contain HK$. Dispatched a correction to the i18n subagent to keep only the `{value}` placeholder.

## 2026-11-23T13:36:03Z

- Reviewed the completed GTFS subagent diff: duration-weighted average headway now produces per-line boarding waits, route_long_name supplies full MTR display names in a new `n` field while `l` codes remain unchanged, datasets were regenerated, and the service-worker cache is `zg852-v32`.

## 2026-11-23T13:34:17Z

- Began the next change set with five parallel subagents: GTFS duration-weighted headway waits plus full MTR line names and SW cache `v32`; global time/fare fairness metric and fare grids in routing/state; i18n key repair with `intNum()` and an i18n pre-commit hook; UI fairness control, integer minute display, and full line-name chips; and matching test/docs updates.
- Explicitly preserved the previous requirements: no start hints, i18n raw-key fallback, per-person walk tolerance, sticky rightbar options/results, leftbar route-detail flip, and explicit selection revealing detail.

## 2026-11-23T13:25:13Z

- Integrated the second change set: removed all start-place hints, added `t()` fallback plus SW cache `zg852-v31`, added per-person `walkMinutes` (default 20, whole-trip walk preference), moved sticky options/results to the rightbar and route detail to the leftbar flip face, and wired map/result selection to reveal that face.
- Fixed integration gaps: result-row clicks now call `selectResult(..., true)` so selecting a result flips the leftbar, and updated Playwright selectors/expectations for the new two-face layout and always-visible rightbar results state.
- Verified `npm run lint`, the full `npm test` suite against built `public/` (60 passed), and `git diff --check`; all 15 i18n catalogs keep identical key sets. Ready to commit and push.

## 2026-11-23T13:01:33Z

- User asked to commit and push. Working tree contains the integrated UI/routing/data changes plus pre-existing uncommitted edits to `AUDIT-REPORT.md` and `observations.md`.
- Plan: keep the audit-report refresh in its own commit, then commit the feature work (including this log) and push both to `origin/main`. Verification before commit: lint clean, 59 Playwright tests passed.

## 2026-11-23T12:19:38Z

- All four subagents finished and their work was integrated. The GTFS pipeline now adds per-edge `g` geometry anchored to stop coordinates (55,583 aligned arrays; 62% of hops detailed) and `network.json` grew from 2.2 MB to 5.5 MB; `graph.json` and `nodes.json` stayed identical.
- Fixed two integration defects found by the full suite: rail chip labels became `MTR MTR TWL`, and the old no-fit tests relied on the removed 15-minute budget. Rail labels are now normalised to `MTR TWL`; no-fit tests use four spread-out starts while keeping the fixed 60-minute cap.
- Also switched leg fare chips to the localised `results.fareTotal` string so they read `Fare HK$…`, and refactored route-chip rendering into a `legChip()` helper.
- Verified `npm run lint` and the full `npm test` suite against built `public/`: 59 passed, 0 failed. `git diff --check` is clean; temporary probe spec and `__pycache__` are gone.
- `AUDIT-REPORT.md` retained its pre-existing uncommitted changes; I did not edit it.

## 2026-11-23T12:07:26Z

- The UI/state/build agent finished. Reviewed its diff: move controls and budget UI/state are gone, the fixed 60-minute cap is wired through the engine, the rightbar footer/Process page/share status are in place, and build/cache/docs are updated.
- Verified all 15 i18n catalogs parse with identical 148-key sets, including `legal.process`, `route.getOn`, and `route.getOff`, with removed budget/move keys absent.
- Cleaned stale budget references in `PRIVACY.md` and the local audit checklist. `src/js/routing.js` and `src/js/map.js` still show the pre-data-agent state, so the GTFS-shape agent is the only one still running.
- No full build/lint/test run yet.

## 2026-11-23T12:06:12Z

- The Playwright agent finished and both test files pass `node --check`; `git diff --check` is clean for the tests and stylesheet.
- Test updates now cover the removed move/budget controls, the new rightbar footer and Process legal page/dialog, visible share status, structured ride-leg cards, GTFS `g` geometry in `network.json`, rendered multi-vertex ride paths, and leg-fare reconciliation.
- The data/GTFS/routing/map and UI/state/i18n/build agents are still running; no full build, lint, or Playwright verification yet.

## 2026-11-23T12:05:03Z

- Started the requested changes with four parallel subagents using disjoint file ownership: data/GTFS shapes + routing + map, UI/state/i18n/build/docs, `src/styles.css`, and Playwright tests.
- The stylesheet agent finished: removed move/arrow and ride-text CSS, added the 6px header subtitle spacer, footer flex layout, share-status pill, and three-row route-card styles. Its diff was reviewed and looks consistent.
- The other three agents are still running. Current tree shows partial edits across app/state/i18n/tests and a new `src/process.html`; `scripts/__pycache__/` appeared from running the graph script and must be removed before finishing.
- No lint or Playwright run yet; integration and verification come after all agents finish. `AUDIT-REPORT.md` and the existing observations blocks remain untouched.

## 2026-11-23T11:32:30Z

- Familiarized with the repo; made no code changes. It is a static, client-side HK fair meeting-point finder built with Vite, Leaflet, MapLibre, and hand-written multi-modal routing, with 15 locale catalogs and 55 Playwright specs.
- Key structure: `src/js/store.js` holds shared state, `engine.js`/`routing.js` solve and rank fair cells, `ui.js`/`map.js` own behaviour, `static/data/` holds generated graph and POI files, `scripts/finalize.mjs` writes headers and patches the `zg852-v29` service worker.
- HEAD is `ec1f9c8`; only `AUDIT-REPORT.md` and this observations file are modified in the working tree. Route-affecting edits must call `scheduleRecompute()`, and cached-asset edits need an `sw.js` version bump plus matching finalize patch strings.

## 2026-11-23T03:53:00Z

- Fixed five audit defects and pushed `a20664a` then `fff4d71` to `origin/main`.
- A failed map layer stayed on the map and aborted search. A late Photon reply reopened the place list. Two-character Chinese names never searched. The phone form now sits above the map. Legal pages have social tags. The worker cache is `zg852-v27`.
- The bus-stop meeting title was left as it is. That name is the stop in the cell. `npm test` passed 55 tests. The live site does not have this build until the next deploy.

## 2026-11-23T03:33:00Z

- Audited live `https://zg852.pages.dev/` again and replaced the empty `AUDIT-REPORT.md` with this run.
- The graph script printed `ISSUE_COUNT 0`. Live `network.json` matches the tree. `npm test` against the live origin passed 50 tests.
- Six live issues are in the report. The largest are a WebGL2 failure that breaks search, a place list that reopens over the next field, and a silent result for `中環`.

## 2026-11-23T04:10:00Z

- Deploy run `45109888063` succeeded. `https://zg852.pages.dev/` no longer has the options-panel beta title or switch. The header badge remains. The service worker cache is `zg852-v29`.

## 2026-11-23T04:08:00Z

- Removed the options-panel beta title, switch, and experimental note. The header badge remains the switch. Interest sliders still appear when the badge is on. Pushed `ec1f9c8`.

## 2026-11-23T04:05:00Z

- The first push `eb0ee80` failed lint, so the site did not update. `ce7a16d` removed the control character that blocked lint. Deploy run `45109457751` succeeded. `https://zg852.pages.dev/` now serves the Beta badge, and the service worker cache is `zg852-v28`.

## 2026-11-23T04:02:00Z

- Pushed the header Beta badge as `eb0ee80` to `origin/main`. The badge was only in the local working tree before this push.

## 2026-11-23T04:00:00Z

- The header now starts with a Beta badge. It is 36px tall and sits before the saved-people button. A click turns interest preferences on or off, and the options switch follows that state. The tooltip says interest preferences can change the areas on the map. `npm test` passed 55 tests. The service worker cache is `zg852-v28`. This change is not committed.

## 2026-11-23T03:41:30Z

- Pushed `8e069d7` to `origin/main`.

## 2026-11-23T03:41:00Z

- The header now has three 36px buttons. Saved people, share, and language each use a 12px icon. The language name is not painted. Share is in the header.
- The left sidebar scroll width now equals its client width. The extra width came from a tooltip that laid out past the right edge. `npm test` passed 50 tests.

## 2026-11-23T03:27:00Z

- The local preview server on port 8765 stopped after the size check. That stop was intentional so the test suite could bind the same port. The compact chrome commit remains `442676f` on `origin/main`.

## 2026-11-23T03:26:00Z

- Pushed `442676f` to `origin/main`. The commit is `DESIGN.md`, `src/styles.css`, and `static/sw.js`. `observations.md` and `AUDIT-REPORT.md` stayed uncommitted.

## 2026-11-23T03:25:00Z

- Built `public/` and measured the compact scale. Desktop header is 52px, fields and icon buttons are 36px, card icons are 14px, chips are 32px, and body text is 14px. The header plus the layout equals the viewport on both 1280x800 and 390x844.
- A fixed `100vh - 96px` phone offset clipped the page. The layout now fills the space under the header.
- `npm test` passed 50 tests. Service worker cache is `zg852-v25`.

## 2026-11-23T03:20:00Z

- The page chrome is too large. `DESIGN.md` now records a compact scale. Controls are 36px, the base icon is 12px, and button icons are 14px. Body text stays 14px.
- One worker is editing `src/styles.css` to that scale. Browser check, commit, and push come after that edit.

## 2026-11-23T03:11:00Z

- Replaced the GitHub secret `CLOUDFLARE_API_TOKEN` with the API token from the Cloudflare create-token screen. `tokens/verify` returned active, and Wrangler listed the `zg852` Pages project with that token. The token value was not written into the repo.

## 2026-11-23T03:08:00Z

- A Wrangler refresh returns a new access token and a new refresh token. The old refresh token stops working. GitHub Actions cannot save that new refresh token with the default `GITHUB_TOKEN`.
- Restored the local Wrangler login after a refresh, and updated `CLOUDFLARE_API_TOKEN` to that new one-hour token. It expires about 2026-11-23T04:07:56Z.

## 2026-11-23T03:05:00Z

- Set GitHub secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` on `viscory/zg852`. The token is the current Wrangler login. It expires at 2026-11-23T03:59:49Z. This login cannot create a long-lived API token. The API returned 403.
- Reran the failed deploy job on run `45103410459`. The test job had already passed.

## 2026-11-23T03:00:00Z

- Committed the audit fixes as `b12991c` and pushed `main` to `origin`.
- GitHub Actions deploy still has no Cloudflare secrets, so I deployed with the local wrangler login. Production `sw.js` is now `zg852-v24`.
- `https://zg852.pages.dev/definitely-not-a-page` returns 404. The deployment URL is `https://f8e0f31b.zg852.pages.dev`.

## 2026-11-23T02:57:00Z

- The live Playwright job finished with 50 failed and 0 passed. The live journey probe finished with exit 0. Both results are already in the 02:54 UTC section of `AUDIT-REPORT.md`.

## 2026-11-23T02:56:00Z

- Ran the live audit skill against `https://zg852.pages.dev/`. Appended the section to `AUDIT-REPORT.md`.
- The local graph script printed `ISSUE_COUNT 0`. The live graph is the old one. Airport to Tsing Yi is 24.47 minutes, and 40 short hops take 15 minutes or more. The live worker is `zg852-v21`.
- `TEST_BASE_URL=https://zg852.pages.dev npm test` failed 50 tests. Each one waited for `html[data-net=ready]`, and the live tag has no `data-net`.
- Browser checks: Nam Cheong and Tuen Mun with MTR only returned no areas twice. Two Central starts said there are no route legs, twice. `zzzzqqqq` hid the list. Urdu left the people panel at x=0.

## 2026-11-23T02:52:00Z

- The graph check matched the earlier measurements. Airport to Tsing Yi is 13.63 minutes, short slow hops are 0, and the Airport Express fare pair is HK$64.5. It edited nothing.

## 2026-11-23T02:50:00Z

- The source check of the non-graph fixes agreed with the test run. It edited nothing. Live remains `zg852-v21`.

## 2026-11-23T02:46:00Z

- Re-checked the audit fixes. `npm test` passed 50 tests. The shipped graph has Airport to Tsing Yi at 13.63 minutes, zero hops under 800 m that take 15 minutes, and both Yau Ma Tei to Jordan directions at 1.3 minutes.
- Live `https://zg852.pages.dev/sw.js` is still `zg852-v21`. The fixes are in the tree and are not on the public site.

## 2026-11-23T02:44:00Z

- The catalog pass left all 15 files with 148 keys. No non-English file still uses the English attribution sentence. No further edit.

## 2026-11-23T02:43:00Z

- The live route matrix on the old deployment agreed that MTR-only returns areas for the default pair and for Central to Sha Tin. That run did not change the tree.
- The MTR fare page download returned an empty file, so the Airport Express table already in `src/js/config.js` was left as it is. The fare test still checks that a Tsim Sha Tsui to Airport result is above HK$40.

## 2026-11-23T02:42:00Z

- Added a Playwright check that an MTR-only Tsim Sha Tsui to Airport search shows a fare above HK$40. The test passed. The full suite before that was 49 passed.

## 2026-11-23T02:40:00Z

- Implemented the audit fixes in the tree. No deploy and no commit.
- The graph builder retimes long 45 km/h rail hops at 80 km/h, caps hops under 800 m that take 15 minutes or more, and labels ferry and light rail separately. Airport to Tsing Yi is 13.63 minutes. The 51 minute bus hop is gone.
- MTR-only Nam Cheong and Tuen Mun now returns an area because a station may have an 8 minute gap. Identical Central starts say "Already there". An empty Photon result shows a no-match line.
- The service worker is `zg852-v24`. It keeps the shell and uses the network first for data. A missing WebGL map no longer stops the rest of startup. `--subtle` contrast is 7.06:1. Controls are 44px. Urdu puts the people panel on the right.
- `npm test` passed 49 tests.

## 2026-11-23T02:36:00Z

- Added the repo skill `.cursor/skills/audit-live-zg852/`. It audits https://zg852.pages.dev/ the same way as the live QA pass: evidence twice, live origin only, and a graph script for Airport Express speed, short bus hops, and station positions.
- `python .cursor/skills/audit-live-zg852/scripts/graph_sanity.py` exits 0. On the current tree it printed `ISSUE_COUNT 0` and line codes 0, 1, 2, and 3.

## 2026-11-23T02:42:00Z

- Translated the catalog strings for attribution, empty routes, budget ends, credits, zoom, map reports, empty search, ferry, light rail, and map start failure.
- All 15 catalogs have 148 keys. The key set matches `en.json`. No non-English file keeps the English attribution sentence.
- French and Spanish budget ends stay `15 min` and `180 min` because those catalogs already use `min`.

## 2026-11-23T02:28:00Z

- The MTR cell trace finished. Fair areas are stations, exits, and bus stops. MTR lines stop on platforms, which are not candidates. For Nam Cheong and Tuen Mun at 90 minutes and 10% tolerance, rail reaches 85 stations and the closest pair still fails the band, so MTR-only is empty. Both modes still finds bus-stop cells.
- Added that keep-test change to the fix plan. Kind 1 stations may have a gap of up to 8 minutes. Exits and bus stops stay on the old rule.

## 2026-11-23T02:26:00Z

- The live MTR matrix command finished with exit 0. It wrote 14 result rows. Those rows are already in the data-correctness section of `AUDIT-REPORT.md`.

## 2026-11-23T02:25:00Z

- Checked whether live trip results are true, and appended that pass to `AUDIT-REPORT.md`.
- MTR-only is not empty. Twice each, Tsuen Wan plus North Point, Central plus Sha Tin, and Central plus Kowloon Tong returned five areas whose steps are MTR.
- Station coordinates for 22 known stations are within 400 m. Island, Tsuen Wan, Kwun Tong, and East Rail station order matches the real lines.
- The Airport Express error is in the GTFS feed. Trip `MTR-AEL-DT` clocks AsiaWorld-Expo at 00:00:00 and Hong Kong at 00:40:27. The shipped Airport to Tsing Yi edge is 24.47 min. 156 of 256 rail edges match 45 km/h.
- Forty bus edges are under 800 m and at least 15 min. The worst is route 88R, 51.1 min for 270 m. Ferry route 7006 is stored as a bus.
- The existing MTR-only end-to-end test only checks that heat cells appear. It does not check a time or a line.

## 2026-11-23T02:18:00Z

- Audited the live site `https://zg852.pages.dev/` only. Wrote the report to `AUDIT-REPORT.md`. No source fix, commit, or deploy.
- Production at 02:13 UTC was still service worker `zg852-v21` with the header status line. The later `zg852-v23` notes in this file were not on the origin yet.
- `TEST_BASE_URL=https://zg852.pages.dev npm test`: 41 passed, 2 failed. Both failures fetch `/_headers`, which returns the home page with status 200.
- Highest live defects: unknown URLs return the home page at 200; no WebGL2 aborts startup on "loading" with zero person cards; an offline reload fails because `/` is not handled by the worker; Airport Express Airport to Tsing Yi is shown as 30.5 min and HK$13.2.
- Also confirmed: empty Photon success is silent; English attribution, credit line, "15 min"/"180 min", and "Zoom in" remain in all 15 locales; Urdu sidebars stay in the left-to-right places; `--subtle` contrast is 3.54:1; several targets are under 44px; `PRIVACY.md` denies the font glyph request that cold loads make to `tiles.openfreemap.org`.
- Cold Fast 3G plus 4× CPU, cache off, twice: map ready at 11.1 s and 11.2 s, about 1.29 MB on the wire. `network.json` is 589 KB and takes 6.6 s. Lighthouse 12.8.2 scores: performance 86, accessibility 96, best practices 96, SEO 100. That Lighthouse run hit the WebGL2 failure and did not load the graph.

## 2026-11-23T02:10:00Z

- Removed the header line "Browser-side routing. Timetable: network ready Saved on this device."
- Deleted `header.status` and `header.saved` from all 15 catalogues, and the `.status` CSS rules.
- Network readiness is now `document.documentElement.dataset.net`. Tests wait on that attribute. Service-worker cache is `zg852-v23`.
- `npm test` passed 43 tests.

## 2026-11-23T02:08:00Z

- Committed the sidebar flip and the 13px Jyutping as `0c93edf` and pushed it to `main`.

## 2026-11-23T02:05:00Z

- Made the Jyutping `zau6 goek3` 13px. It stays italic and uses the lighter `--subtle` color. The name 就腳 stays at 20px.
- The left sidebar now has two faces. People are the default. Results stay hidden until the user swaps or presses Search.
- The swap control is `#swapFace`, an icon button at the top right of the left sidebar. `setSidebarFace()` in `src/js/ui.js` flips the stage on the Y axis, then shows the other face. Reduced motion skips the animation.
- Search (`#go` and `#emptyRun`) opens the results face. Later recomputes do not pull the user back.
- Added `sidebar.swap` to all 15 catalogues. Bumped the service-worker cache to `zg852-v22`.
- `npx eslint .` is clean. `npm test` passed 43 tests. The locale test needed a swap back to people before it could click Add. Changes are not committed.

## 2026-11-23T01:46:00Z

- Removed the English name "Zak Geok" from the header, page titles, meta tags, catalogues, legal pages, README, and `llms.txt`. The visible heading is now 就腳 plus the Jyutping `zau6 goek3`.
- The Jyutping sits in `h1 .jyutping`. It is italic, weight 400, and uses the lighter `--subtle` color. `app.title` stays plain text because the document title cannot carry style.
- Person-card icon buttons now use `--field` (39px), the same height and width as the text inputs. The pin column uses the same size.
- Bumped the service-worker cache to `zg852-v21`.
- `npx eslint .` is clean. `npm test` passed 43 tests, including the new heading style check and the input-to-icon size check.

## 2026-11-23T01:50:00Z

- Committed and pushed the dead-code removal as `52ed9c2` on `main`. 20 files, 19 insertions, 202 deletions.
- CI run `45095516256`: `test` job passed. `deploy` job failed. Root cause: the repo has no `CLOUDFLARE_API_TOKEN` or `CLOUDFLARE_ACCOUNT_ID` secrets, so wrangler cannot authenticate in Actions. This is the same failure as run `45094151842` at 01:21.
- Deployed by hand instead: `npm run pages:deploy` with the locally authenticated wrangler. Upload succeeded, deployment `37d8bbff`.
- Verified production at `zg852.pages.dev`: `sw.js` serves `zg852-v20`, `en.json` no longer holds any removed key, the bundle no longer holds `personColor`, and `/`, `/app.js`, `/i18n/en.json` all return 200.

## 2026-11-23T01:42:00Z

- Executed the dead-code removal. Deleted `personColor` and 15 unused `ICONS` entries in `src/js/util.js`, `oldWeight` and `oldRecent` from `KEY` in `src/js/config.js`, and the `.icon-reset`, `.options-divider`, `.linkish` rules in `src/styles.css`.
- Stripped the 13 unused i18n keys from all 15 catalogues in `static/i18n/`. 195 lines removed, none reformatted.
- Bumped the service-worker cache to `zg852-v20`. `finalize.mjs` patch strings still match.
- One edit error: a first `sed` pass on `styles.css` used off-by-one line numbers and deleted two innocent lines. Restored from git and redid the deletions with `StrReplace`. Final diff verified as exactly three removed lines.
- Verification: `npx eslint .` clean, `npm test` green with 43 passed. Over-exported symbols were left as-is, per the audit report.

## 2026-11-23T01:40:00Z

- Ran a read-only dead-code audit on request. No code changed.
- Method: read every module in `src/` and built the call graph by hand. ESLint `no-unused-vars` passes clean, so no unused imports exist. Verified each export, store field, DOM id, CSS class, and i18n key by grep across `src/`, `tests/`, `scripts/`, `static/`.
- Confirmed dead: `personColor` in `src/js/util.js`; `KEY.oldWeight` and `KEY.oldRecent` in `src/js/config.js`; the `reset` entry in `ICONS`; the `.icon-reset`, `.options-divider`, `.linkish` rules in `src/styles.css`.
- Confirmed dead i18n keys in all 15 catalogues: people.centre, people.drag, people.hintPinMode, people.librarySaved, people.libraryUpdated, results.shown, results.score, results.selectPrompt, map.routes, map.pinHint, route.leg, results.fit, share.copy.
- Also flagged 30 exported symbols with only same-module callers (over-exported, not dead). User wants to verify before any deletion.

## 2026-11-23T01:35:00Z

- Committed the security fixes as `5d6f151` on `main`. Seven files, 43 insertions, 15 deletions. Working tree clean.
- First commit attempt was rejected by the pre-commit hook. It found that an earlier prepend had deleted the `## 2026-11-23T01:32:00Z` header line in this file. Restored the header and recommitted.
- The hook works as intended. It checks the staged diff for any removed line in `observations.md`.

## 2026-11-23T01:33:00Z

- Executed the security fixes from the audit, user said "execute".
- Corrected the audit: a strict Content-Security-Policy already ships. `scripts/finalize.mjs` writes `public/_headers` with `script-src 'self'`, so the crafted-link payload could not run script on the live deploy. The code fixes stay primary.
- `normalizePerson` (`src/js/state.js`) now always generates the person id (`p${i+1}`) and rejects coordinate origins outside `HK_BBOX`. This closes the unescaped `id` injection in the `makeCard` template.
- `HK_BBOX` in `src/js/config.js` is now a numeric array; `HK_BBOX_STR` serves the Photon `bbox` parameter in `src/js/search.js`.
- `src/js/map.js` wraps both `bindTooltip` strings in the existing `esc()`. Leaflet treats string tooltip content as HTML.
- Bumped the service-worker cache to `zg852-v19` for the changed bundle. `finalize.mjs` patch strings were unaffected.
- `tests/production-smoke.spec.js` now reads the cache name from `static/sw.js` and passes it into `page.evaluate` as an argument, so future version bumps do not rebreak the test.
- Verified against the built `public/` output with a crafted `#s=` link carrying `<img src=x onerror=...>` in both `id` and `name`: zero `onerror` attributes, no raw `<img` tag in cards or tooltip, tooltip shows the payload as text, no script executed.
- Full Playwright suite green: 43 passed. Changes left uncommitted.

## 2026-11-23T01:31:00Z

- Ran a poteto-mode security audit of the whole app; read all `src/` modules, `sw.js`, and `wrangler.toml`.
- Confirmed the app has no backend and no mutations. All network calls are GETs: Photon place search, OpenFreeMap tiles, same-origin data and i18n files.
- Found one real attack class: the shared `#s=` URL state is attacker controlled. Two fields reach HTML unescaped.
  - `person.id` is kept from the hash in `normalizePerson` and injected unescaped into the `makeCard` template (`ui.js` `id="name-${id}"` and similar).
  - `person.name` reaches Leaflet `bindTooltip` as HTML at `map.js:89` and `map.js:192`; Leaflet treats string tooltip content as HTML.
- Fixes chosen: stop trusting `raw.id` in `normalizePerson` (always generate), and wrap tooltip strings with the existing `esc()`.
- Lower priority: `openLegal` assigns fetched HTML to `body.innerHTML` (first-party static files only); no Content-Security-Policy is set; shared origin lat/lon only pass `isNum`, with no bounds check.
- Verified healthy paths: Photon query uses `URLSearchParams`; all other user text renders through `esc()`; localStorage restore paths clamp and whitelist; `sw.js` serves same-origin GETs only; legal page kind is whitelisted.

## 2026-11-23T01:32:00Z

- Executed the audit plan: deleted the dead `/vendor/lucide/` service-worker branch and the stale `vendor/**` eslint ignore.
- Added caches: `Intl.NumberFormat`/`PluralRules` per locale, lowercase node names from `loadNodes`, and a memoized `districtFor`.
- Deduplicated: one `cellToResult` for engine and map, one `buildSettings`/`nextSeq` for restore paths, one `commitPeople` for the six render-save-recompute sites, one `setLabel` for the tooltip trio, one `normFocus`.
- Fares now compute once per route inside `describe`; `prepareRoutes` no longer recomputes.
- Cached Dijkstra solutions keyed by origins, mode mask, and budget; tolerance-only changes skip `solve`.
- Measured with an interleaved Playwright probe (7 runs per side): tolerance recompute p50 191 ms to 42 ms; budget recompute p50 191 ms, unchanged. Control path confirms Dijkstra was the limiter.
- Baseline and post-change Playwright suites both green at 43 passed.

## 2026-11-23T09:27:00+08:00

- Read README, CREDITS.md, tests, and static layout to learn the live surface of zg852.pages.dev.
- Wrote a long audit system prompt for a fresh agent to report all live-deploy issues.
- Prompt covers A–O audit areas: load, core journey, routing sanity, search, i18n (15 locales), PWA/sw, performance, a11y, mobile, SEO, legal, data integrity, console sweep, storage.
- Prompt enforces evidence rules, severity + confidence scale, fixed report format, read-only repo access, and the TEST_BASE_URL smoke run.

## 2026-11-23T01:30:00Z

- Ran a read-only Investigation sweep of the whole app: every module in `src/js/`, `app.js`, `index.html`, `sw.js`, and `finalize.mjs`, with call paths traced across modules.
- Found the duplicate cell-to-result mapping in `engine.js` compute and `map.js` buildResultFromCell; extraction into one helper is the top dedup candidate.
- Found fares computed three times per route: twice inside `describe` and once more in `prepareRoutes`.
- Found the biggest latency win: a tolerance-slider change re-runs Dijkstra `solve`, but `solve` depends only on sources, mode mask, and budget, not tolerance, so cached grids could skip it.
- Found easy wins: cache `Intl.NumberFormat`/`PluralRules` per locale, precompute lowercase node names for `searchPlaces`, memoize `districtFor`, debounce `localStorage` writes, and remove the dead `/vendor/lucide/` branch in `sw.js`.
- Confirmed existing caches work well: Photon geoCache, network and POI load guards, i18n catalogs.

## 2026-11-23T01:26:00Z

- Learned the brand's Chinese name is 就腳 (Jyutping zau6 goek3), not 擇角; replaced it and the Mandarin pinyin bracket across all 15 catalogs, pages, legal documents, SEO files, and tests.
- Learned every `vendor/` file was an unpatched or import-only copy of an npm package, so the vendored tree was safe to delete.
- Migrated the build to Vite: `src/` is the app root, `static/` holds served-verbatim files, `app.js` and `app.css` are minified bundles, and Lucide icons from `lucide-static` are inlined into the stylesheet as data URIs; deleted the 2.2 MB `vendor/` tree.
- Rewrote legal pages to share `src/legal.css` instead of inline `<style>` blocks, which the production CSP (`style-src 'self'`) was blocking.
- Found and fixed a deploy bloat bug: the 19 MB raw GTFS feed and the unused 7.4 MB `graph.json` were being copied into `public/`; `scripts/finalize.mjs` now enforces a deploy allowlist, cutting the payload from 32 MB to 6.1 MB.
- Copied `maplibre-gl-worker.mjs` next to the bundle because bundled maplibre-gl resolves its worker relative to the bundle URL.
- Extended CI: test job (lint + build + Playwright) plus a `deploy` job that publishes every green push to `main` via wrangler; it needs `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` secrets.
- Bumped the service-worker cache to `zg852-v18`, updated its precache list for the bundle layout, and reworked source-text tests for minified output.
- Added critical-path tests: service-worker precache contents, Photon-outage fallback message, and budget-change auto-recompute.
- Refreshed icon styling: `--icon` size token, unified per-context sizes, and hover/press transitions on icon buttons and chips.
- Verified: `npm run lint` clean and `npm test` passes all 43 tests.

## 2026-11-23T01:16:00Z

- Learned the repo is a no-backend static site: dense 1284-line `app.js`, Python GTFS/POI pipeline, Cloudflare Pages build with `_headers`, and 40 Playwright tests that already ran against the built artifact.
- Reorganized for production: moved all deployable sources into `src/`, split `app.js` into 12 focused modules under `src/js/` with a single `store` for shared mutable state, and isolated the routing engine (solver, fares, leg narration, fair cells) in `src/js/routing.js`.
- Moved `build_graph.py` and `build_poi_index.py` into `scripts/` and fixed their repo-root path resolution.
- Updated `scripts/build-pages.mjs` for the `src/` layout, added a `/js/*` no-cache header rule, bumped the service-worker cache to `zg852-v17`, and added the new modules to its precache list.
- Added GitHub Actions CI (lint + build + Playwright on push/PR), ESLint flat config with zero current errors, `npm run lint` and `npm run serve` scripts, and updated README/AGENTS.md and the two source-text-pinning tests.
- Verified: function inventory matches the original (130 functions, plus `createMap`), `npm run lint` clean, `npm run build` clean, and `npm test` passes all 40 tests against the built artifact.

## 2026-11-23T00:20:14Z

- Verified `.githooks/pre-commit` rejects edits to existing `observations.md` lines and accepts prepends.
- Committed the branding, i18n, recenter, auto-recompute, service-worker, and Playwright changes; pushing to `origin/main` follows in this turn.

## 2026-11-23T00:18:54Z

- Learned the deployed `public/` artifact and source tests had diverged: tests previously served the source tree, so broken branding/icons and stale i18n responses were not caught.
- Added root `AGENTS.md`, prepend-only `observations.md`, `.githooks/pre-commit`, the npm `prepare` hook, and README documentation.
- Restored the requested header copy (`擇角 Zak Geok [zé jiǎo]` and the exact English subtitle), removed the old Cantonese meaning line, and updated all 15 i18n catalogs plus no-JavaScript fallbacks.
- Moved recenter onto the Leaflet map beside zoom, made i18n network-first, bumped the service-worker cache to `zg852-v16`, and wired `scheduleRecompute()` into origin, person, and directory changes.
- Reworked Playwright to build and serve `public/`, then added smoke coverage for assets/icons, exact header copy, raw-key leakage, focus and fare visibility, stale catalogs, auto-recompute, and recenter placement.
- Verified `npm test`: 40 tests pass against the built artifact.
- Next: verify the observation hook, commit, and push.
