# Changelog

## Unreleased

### test: stop the briefing suite from failing across utc midnight

- `tests/test_briefing.py`, `tests/test_decisions.py` and `tests/test_meeting_prep.py` captured `datetime.now()` once at import and reused it for every "today" assertion. A CI run that started before 00:00 UTC and executed the assertions after it failed four briefing tests on `main` (the store's clock had rolled over, the module constant had not). The three modules now read the clock at each call.

### fix: make the read-only MCP profile stop writing

- `read_only` was enforced at the tool dispatcher, but two writes happened *below* it, inside allowed read tools: every `recall_memory` / `ask_memory` inserted a `recall_log` row (and pruned older ones), and the freshness-required graph reads — `memory_trust`, `list_low_trust_memories`, `list_conflict_candidates`, `list_entities`, `about_entity` — rebuilt the entity, trust and conflict tables. `MemoryEngine.read_only` is now set from the resolved profile, and all three effects (recall-log row, derived-state rebuild, reinforcement) are suppressed, so a `read_only` session leaves the store byte-for-byte unchanged. The profile's own tests now measure that on the database with a SQL write spy, not on the advertised tool list.
- The profile-boundary suite gains an allowlist for the writes `minimal`/`work` may carry, so a new destructive tool tiered below `admin` fails the suite instead of shipping quietly.

## 2.38.2

### Upgrade notes

- **The `/wiki` page can build now.** It gains **Build Wiki / Rebuild Wiki**, calling the server-authorized build endpoint. The build runs the deterministic default with LLM summaries off and never mutates the authoritative memory rows; server-side authorization still stops a read-only principal from writing Wiki files. The packaged dashboard under `server/dashboard/` is regenerated, so an upgraded install shows the button — this is the copy that was missing, because the feature merged after v2.38.1 and no release had repackaged the dashboard since.

### feat: build the source-linked Wiki from the dashboard

- The `/wiki` page can now create or rebuild the derived Wiki directly in the application through the existing server-authorized endpoint. The action keeps LLM summaries disabled by default, refreshes the build status, and reports page counts. Backend authorization remains in force, and the build does not modify the underlying memory records.

### docs: add Deploy on Hostinger button

- The README links a one-click Hostinger deployment template next to the PyPI badge.

## 2.38.1

### Upgrade notes

- **Three dashboard pages are gone.** `meeting-prep`, `people` and `organizations` are removed from the dashboard, the sidebar and the home page; their routes 404. The REST endpoints behind them (`GET /api/v1/people`, `/api/v1/organizations`, `/api/v1/meeting-prep`) and the `meeting_prep` MCP tool are unchanged, so API and MCP clients keep working.
- **The token screen now tells you where the token comes from.** If `LEVH_TOKEN` is set, `levh serve` prints a line saying the dashboard and every `/api/*` call need it, and the token prompt names the variable, explains it is a value you choose, and shows the command to generate one. The server never prints the token itself.

### fix: give the token gate a recovery path instead of a dead end

- A dashboard behind `LEVH_TOKEN` opened into a token prompt that only said to ask the server administrator. On a local, single-user tool the administrator is the reader, and the server never prints the token, so the screen was a dead end: nothing said where the value came from or how to make one. The prompt now names `LEVH_TOKEN` as the source, states the value is whatever the server was started with (shell, `.env` or Docker environment — `.env` is not auto-loaded), says there is no default and the server never prints it, and shows the command that generates a value. `levh serve` announces the gate in its banner, and the non-loopback refusal prints the generation command instead of only telling the operator to set a strong token. The token value is never echoed on any of these paths, and `README`/`docs/configuration.md` document the same recovery path.

### refactor: drop the meeting-prep, people and organizations dashboard pages

- Three dashboard pages shipped before the memory-backed briefs behind them were trustworthy, so they rendered empty shells and put unproven surfaces in the nav. The pages, their sidebar entries, their API client methods and their catalogue keys are removed, and the home page drops the corresponding cards. The REST endpoints and the `meeting_prep` MCP tool stay.

## 2.38.0

### Upgrade notes

- **The Wiki now surfaces conflict candidates.** A build reads the open conflict candidates LEVH already flagged and adds `wiki/conflicts.md`, a *Conflict candidates* section on each shared entity page, and a `conflicts` map in `manifest.json`. It never runs detection itself — a build stays a read of LEVH state — and it labels each row a candidate, not a verdict. The `/wiki` dashboard page shows the count. `lint` gains `unreachable_page` and `conflict_source_missing`. Rebuild your Wiki after upgrading to generate the new page.

### feat: surface conflict candidates in the generated Wiki

- The Wiki showed evidence and co-occurrence but had no view of the contradictions LEVH had already flagged, so the one place a reader looks for "what disagrees here" was silent. A build now reads the **open conflict candidates another LEVH pass recorded** — it never runs detection, because detection writes rows and a build must stay a read of LEVH state — and renders them three ways: a new `wiki/conflicts.md` catalog, a *Conflict candidates* section on each shared entity's page, and a `conflicts` map in `manifest.json`. Every row links to both raw snapshots and is labelled a candidate, not a verdict; the Wiki still never decides which memory is true. The read is bounded (500 candidates) and a failure degrades to an empty list reported in the build result (`conflict_read_error`) instead of failing the evidence build. `wiki/conflicts.md` is linked from `wiki/index.md`, and `GET /api/v1/wiki/status` and the build response expose the count.

### feat: report semantic problems in `lint`

- `lint` caught digests, hashes, missing files and broken links, but a page that no index link reached and a conflict candidate pointing at a since-forgotten memory both passed as "ok". Lint now adds **`unreachable_page`** (a registered page `wiki/index.md` does not link to) and **`conflict_source_missing`** (a candidate whose memory is no longer indexed), so a reader cannot be silently walled off from a page and a stale contradiction cannot outlive its source. Both checks stay read-only.

### feat: make the Wiki build log greppable

- The append-only `wiki/log.md` was a flat run of `- <timestamp> — build: ...` bullets, so `tail -1` was the only easy way to read it and `grep` had nothing stable to anchor on. Each entry now starts with a `## [<timestamp>] build | N memories | N pages` header and keeps its counters on a single `- build: ...` detail line, so `grep '^## \[' wiki/log.md | tail -5` lists recent builds. The `conflict candidates: N` counter joins the line.

### fix: report accurate Wiki build page counters

- A first Wiki build reported more changed pages than it had: `pages_changed` folded in the `wiki/index.md` write, which is not part of the manifest `pages` registry, so a build with four pages answered `pages: 4, pages_changed: 5, pages_unchanged: 0` — an invariant (`changed + unchanged == pages`) that no longer held. The append-only build log disagreed with the API for the same run, since it printed the registry count while the response printed the inflated one. `pages_changed` now describes exactly the registry pages, and `index.md`'s change is logged as its own `index changed: yes|no` field, so every counter and the log agree. `tests/test_llm_wiki.py` pins the partition and the log/API agreement across a first and an idempotent rebuild.

### docs: document the dashboard Wiki page

- `docs/llm-wiki.md` described the REST and MCP surfaces but not the read-only `/wiki` dashboard page added in 2.37.0, so the guide never mentioned how to browse the projection in the browser. The guide now has a *Browsing in the dashboard* section that names the page, its read-only scope and the fact that building stays an admin-tier REST/MCP action. The E2E render suite also walks `/wiki/` alongside the other top-level pages, so a hydration error there fails the gate instead of shipping green.

### fix: keep six more developer flags out of the test suite

- The suite owned the store, the LLM variables and the behaviour flags it knew about, but six more variables a developer exports to exercise a feature still reached it and reddened tests for a reason unrelated to the change under test — while CI, carrying none of them, stayed green. `LEVH_SUPERSESSION=1` had the widest blast radius (it retires every near-identical predecessor on write, flipping 25 decision, consolidation and context assertions); `LEVH_LOG_JSON=1`, `LEVH_DOGFOOD_ENABLED=1`, `LEVH_DOCTOR_NO_LIVE_PROBE=1`, `LEVH_ONBOARDING_RECEIPT_PATH` and `AUTO_SUMMARIZE_SESSIONS=1` each reddened a smaller set. `tests/conftest.py` now scrubs every one of them through *every* spelling `get_env` accepts, derived from `accepted_env_var_names`, so the bare and legacy `STACKMEMORY_` spellings cannot bypass it. `LEVH_LOG_JSON` needed more than a scrub: `install_logging` rewrites the root logger's handlers and formatters, which `monkeypatch` does not undo, so `conftest.py` snapshots and restores the root and uvicorn loggers per test, and `server/core/logging.py`'s `JsonFormatter` sets `record.message` the way `logging.Formatter` does — without it, any test reading a captured record's text failed only when an earlier test happened to turn JSON logging on. The `hostile-env` job plants all six as decoys.

## 2.37.0

### Upgrade notes

- **The dashboard now has a `/wiki` page.** The knowledge Wiki — a source-linked Markdown projection of your memories — is readable in the browser instead of only over the API. It is read-only: building stays an admin-tier action. If you run an older packaged dashboard, rebuild or upgrade to see it.

### docs: rewrite the README around the five-minute path

- The README had grown into a design essay — the same point argued in three sections, and a feature list long enough that the install steps scrolled off the first screen. It is now a short overview, a quick start, a one-line-per-feature list and a docs index. The Knowledge Wiki and its dashboard page are listed for the first time.

### feat: browse the knowledge Wiki in the dashboard

- Adds a `/wiki` page and a sidebar entry so the source-linked Markdown projection is reachable without the CLI or MCP: it shows the build status (memories, snapshots, pages, workspace root, LLM-summary state), searches generated pages through `GET /api/wiki/search`, reads a page's Markdown through `GET /api/wiki/pages/{id}`, and lists `GET /api/wiki/lint` issues in a table. The page is read-only — building stays admin-tier and is deliberately not exposed here, so a viewer principal cannot write Wiki files from the browser.

### fix: escape source excerpts in the generated Wiki pages

- Source-memory excerpts were written into generated entity pages, project pages and the source catalog without Markdown escaping, so a Markdown link inside a memory became a live link and `lint` reported it as a broken Wiki link. Excerpts now pass through `_md_inline`, and the link-lint regex matches only single-line, simple-label links, so escaped or multiline Markdown in source-derived text is no longer mistaken for a generated link. `tests/test_llm_wiki.py` covers an ordinary and a malformed multiline link in a source memory.

### fix: keep a developer's embedder mode out of the test suite

- Seven config tests write `embedder_mode="hash"` into a temp config and delete only the bare `EMBEDDER_MODE`, but `get_env` prefers the `LEVH_`-prefixed spelling: a machine exporting `LEVH_EMBEDDER_MODE=local` resolved `local` and reddened the suite for a reason unrelated to the change under test, while CI — carrying no such variable — stayed green. `tests/conftest.py` now scrubs every accepted spelling of `EMBEDDER_MODE`, derived from `accepted_env_var_names`, and the `hostile-env` job plants the decoy so a regression fails there instead of staying invisible.

### fix: keep `levh doctor` and the route tests off the developer's real machine

- The suite pins the store, but two probes still read the machine it runs on: `levh doctor` inspects the interpreter's own `site-packages` for interrupted-install `~` debris, and the supervisor's update state under the user profile. A developer with a wedged pip or a checkout the supervisor stopped updating saw every "doctor is clean" test fail for a reason unrelated to the change under test — invisible in CI, which carries neither.
- The same class of leak reached the route tests: exporting `LEVH_PUBLIC_DEMO=true` to serve a read-only demo turned every writing route test into a `403`. On a stock checkout that is **124 failing tests**, not one.
- `pip_debris.target_site_packages()` now honours `LEVH_SITE_PACKAGES_OVERRIDE` (the escape-hatch shape `LEVH_DOCTOR_NO_LIVE_PROBE` already uses); unset in production, where the interpreter's real `purelib` is the only correct answer. `tests/conftest.py` pins both probes at empty session-temp directories and scrubs `LEVH_PUBLIC_DEMO` alongside the existing behaviour flags, so the suite defines its own environment. The `hostile-env` CI job now plants all three decoys, so a regression fails the gate instead of staying green where CI has no debris.

### feat: add a local source-linked LLM Wiki foundation

- Adds an opt-in Markdown knowledge Wiki over the existing LEVH memory store: credential-redacted source snapshots, generated entity/project evidence pages, a source catalog, `wiki/index.md`, an append-only build log and a digest-checked manifest.
- Exposes build/status/search/page/lint routes under `/api/v1/wiki/*` and MCP tools. Read-only MCP profiles can search, read and lint; building is admin-tier because it writes files.
- Optional cited LLM summaries remain disabled by default, use the existing explicit `ANSWER_MODE=llm` policy, are limited per build and remain review-required drafts. The default Wiki build runs locally without remote LLM calls.
- Documents the source/deletion/privacy contract and adds tests for redaction, idempotency, snapshot tampering and default-off LLM behavior.
- Hardens the rebuild boundary: a malformed or unknown-version manifest is reported and preserved instead of being overwritten or crashing a reader, concurrent builds for one root are serialized, and `tests/test_llm_wiki_hardening.py` covers path/symlink escape, source update/forget lineage, deterministic page bytes, REST/MCP authorization and the mocked LLM draft boundary.

### chore: keep checked-in build output out of Graphify graphs

- `.graphifyignore` now lists `frontend/out/` and `server/dashboard/`. Both are tracked on purpose (the static export and its packaged copy that ships in the wheel), so `.gitignore` does not hide them from Graphify — a tracked path is matched by neither the default read nor `--no-gitignore`. Indexing the minified bundles made them ~30% of the graph and put mangled identifiers at the top of the god-node list. `tests/test_repo_process_files.py` guards the list.

### feat: bulk actions for the memories and graph lists (#562)

- Pin, unpin and delete were one row at a time, which is unusable over a few dozen memories. Every row now carries a checkbox, the header a "select all", and a floating toolbar appears once anything is selected with `Pin (N)`, `Unpin (N)`, `Delete (N)`, `Export JSON` and `Export CSV`. Each mutation is its own API call — so each still produces its own trust receipt, as the fail-closed path requires — and the bar reports progress (`{verb}: {ok} done, {failed} failed`) instead of going silent on a partial failure. Shift+click selects a range, Ctrl/⌘+A selects the filtered set while the list has focus, and delete asks first. The same bar drives the `/graph` entity grid, where the index is read-only so it offers export alone.

### perf: virtualize the memories list (#561)

- `/memories` rendered every fetched row (`limit=200`) as its own card, so scrolling a large set meant 200+ live DOM subtrees and visible jank. The list is now windowed with `@tanstack/react-virtual`: only the viewport plus five overscan rows are mounted, measured off the scroll container. Keyboard navigation is unchanged — the row actions stay real buttons, so Tab and Enter reach them as before — and Ctrl/⌘+A still selects the whole filtered set.

### feat: force-directed, keyboard-accessible relationship map (#559)

- The entity relationship map on `/graph` was a fixed `viewBox="0 0 280 280"` circle: up to eight satellites at hardcoded angles, no zoom, no pan, and a `role="button"` with no `tabIndex` or `aria-label`. It is now `EntityRelationshipMap`, its own component: a deterministic Fruchterman-Reingold layout (seeded PRNG, so the prerendered markup and the first client paint agree and `prefers-reduced-motion` needs no special case), wheel/drag/touch zoom and pan with reset, full keyboard navigation (Tab between nodes, arrow keys to move, Enter/Space to open, Escape to reset) and lazy multi-depth expansion up to three hops. Node radius tracks mention count and edge thickness the shared co-occurrence count.

### fix: build the knowledge constellation from real entity counts (#558)

- The dashboard constellation hardcoded six nodes with fixed `x`/`y`, two of which (`project`, `decision`) the entity index never emits — so they read 0 forever while the real `event` count was never shown. The nodes now come from the five server entity types, sorted by mention count, positioned on a computed ring (no hardcoded coordinates), and a zero-count type is dimmed rather than hidden.

### feat: add cross-entity search to the command palette (#564)

- The ⌘K palette searched memories only, so an entity, project or session the user knew by name was unreachable from the keyboard. A query now fans out across four sources — memories (recall), entities (`/api/entities/search`), projects and sessions — and each hit is grouped under a labelled section. An entity row deep-links to `/graph/?q=<name>`, a project row to `/memories/?project=<name>`, a session row to `/memories/?session=<id>`; memory rows keep the existing content-query link. The calls settle independently (`Promise.allSettled`), so a missing entity index does not blank the memory hits, and the "search failed" state only appears when every source rejected.

### feat: search entities by name on the graph page (#560)

- The graph page offered a type filter and nothing else, so finding one entity in a large graph meant scrolling. A debounced search box now narrows the list by name and carries the query in the URL (`/graph/?q=…&type=…`), so a filtered view can be shared and survives a reload. A query that matches nothing shows a "no match" message naming the term rather than the generic empty state.

### feat: add GET /api/entities/search for the graph page (#569)

- `GET /api/entities` gains `offset` and `q` (case-insensitive substring over the name or entity key), and a thin alias `GET /api/entities/search` exposes the same query under a search-shaped path for the graph page. The literal path is registered above the `/api/entities/{entity_id}` catch-all for the same reason `/stats` is. Existing callers are unchanged: `offset` defaults to 0 and an absent `q` filters nothing.

### feat: add a toast surface for API failures and user actions (#555)

- A failed write used to disappear into `console.error` — the pin, delete, save, reinforce and mark-stale paths on the memories page and the detail drawer all swallowed their errors. A new `components/ui/toast.tsx` renders a portal-based stack with success/error/info variants, and every one of those call sites now reports success or the server's message. The store lives outside React (`useSyncExternalStore`) because it is called from non-component code; the live region is `aria-live="polite"` so a screen reader hears the outcome.
- Deliberately **not** a blanket `api.ts` interceptor: a fetch-level toast would fire on the health poll and on every keystroke of recall. Toasts are raised where a user action has an outcome.

### fix: remember onboarding completion across a server restart (#565)

- The getting-started card re-appeared on every `levh serve` restart because completion was only tracked in the readiness response. It now records a local flag once every readiness check passes, and Settings gains a "Reset onboarding" control to bring the walkthrough back. Reads and writes are wrapped because `localStorage` throws in some private-browsing contexts, and a failure degrades to "not dismissed" rather than breaking the page.

### feat: add a mobile navigation drawer below `lg` (#557)

- The sidebar was `hidden lg:flex`, so on a phone there was no way to reach any route. A new `components/ui/sheet.tsx` (Radix Dialog, same focus trap/Escape/backdrop guarantees as the app's modals) holds the same nav, opened from a hamburger in the header. The nav body is shared between the fixed desktop sidebar and the mobile Sheet, and following a link or pressing Escape closes it.

### fix: apply the saved theme before first paint (#567)

- `next-themes` writes the theme to `localStorage` after hydration, so a returning dark-theme user saw a light flash on every load. A small blocking script in `layout.tsx` now reads the same key and puts `class="dark"` on `<html>` before the browser paints, and the resolved theme is mirrored into a cookie so the choice survives a context where `localStorage` is unavailable. The default moved from a forced `light` to `system`.

### feat: add a keyboard shortcuts help modal on `?` (#568)

- The dashboard had ⌘K, ⌘⇧A and Escape and no way to discover them. Pressing `?` (outside a text field) now opens a categorised list showing the macOS chord and its Windows/Linux equivalent. The list is data-driven, so a new shortcut is a row rather than new markup.

### fix: clear the two advisories and the mount-boundary probe that held CI red

- **`levh update` read a non-checkout on a mount boundary as an error.** git words the same failure two ways: `not a git repository (or any of the parent directories): .git` when the walk reaches the filesystem root, and a two-line `…up to mount point /)\nStopping at filesystem boundary…` pair when it stops at a mount point first. Which one you get depends on whether the directory shares a filesystem with its parents, so `tmp_path` under `/tmp` read as a clean skip while the same directory on a mounted volume read as `error`. `_precheck` now matches `not a git repository` against the whole stderr instead of its last line. The test that pinned the skip passed on `/tmp` and failed on the runner's filesystem, which is why `main` was red on 2026-10-27.
- **`fastmcp` 3.4.7 → 3.4.11** (GHSA-7xgj-8392-5q4r) and **`zod` → 4.6.7** (GHSA-mrhx-c7xc-m3w5), the two `pip-audit`/`npm audit` findings that failed the `pip-audit` and `frontend` jobs. Both are patch bumps within the existing ranges; the `zod` bump is pinned with an `overrides` entry because it is a transitive dependency of `@opengeni/contracts`, not a direct one.

### fix: load the local embedder before the stdio reader starts on Windows

- On Windows, `levh mcp stdio` hung forever on the first recall or store with a local embedder. Loading torch/scipy's DLLs deadlocks while another thread is blocked in a synchronous read on the stdin pipe, and the stdio transport keeps exactly such a thread. `py-spy --native` showed the process at 0% CPU inside `LoadLibraryExW(libscipy_openblas…)`. A plain `import scipy.linalg` with a thread blocked on piped stdin reproduces it, with or without the C runtime's `read` and with `OPENBLAS_NUM_THREADS=1`. Moving the load into a worker thread (#525) does not avoid it.
- On Windows the stdio server now runs `embedder.warm()` before `mcp.run` starts the reader. The model cost (~15-20 s on the reporting machine) moves from the first tool call to startup, so the client's MCP startup timeout must cover it. Other platforms stay lazy, and a `hash` or remote embedder is unchanged because `warm()` is a no-op there.

## 2.36.0

### Upgrade notes

- **MCP clients now see a smaller tool list by default.** `levh mcp stdio` and the standalone SSE server defaulted to the `full` profile — every one of the 74 tools — while the client config LEVH generates already asked for `work`. An unset `LEVH_MCP_PROFILE` now means `work` (29 tools) on both transports. A client that depended on the implicit full surface must set `LEVH_MCP_PROFILE=full` explicitly; `admin` stays available and `minimal` is unchanged. `levh mcp profiles` and `levh mcp config` name the effective profile.
- **New `read_only` profile for external agents.** An explicit allowlist of 36 recall/search/context/metadata reads, enforced server-side at call time, so a client that invokes a hidden write tool by name is refused (`ToolAccessDenied`) instead of executing it. Opt in with `LEVH_MCP_PROFILE=read_only`; see `docs/mcp-client-config.md`.

### feat: add a server-enforced read-only MCP profile for external agents (#530)

- New `read_only` MCP profile for external/cloud agents that may read memory but must never write it. It is an explicit allowlist of 36 recall/search/context/metadata reads, and it is enforced **server-side at call time**: `server/tools/access.py` wraps the FastMCP dispatcher, so a client that invokes a hidden write tool by name gets `ToolAccessDenied` instead of executing it. The size profiles (`minimal`/`work`/`admin`/`full`) still only narrow discovery; `read_only` is the one permission profile.
- `LEVH_MCP_PROFILE` now defaults to `work` on both stdio and standalone SSE, matching the profile generated client configs already write. `full` and `admin` remain explicit opt-ins; `minimal` still means the local capture/recall loop.
- A read-only server does not write on the reader's behalf: startup skips auto-connect and auto-checkpoint, the continuity brief is built without an emission row, and recall/search run with `reinforce=False`. The recall audit log and derived caches can still update, as they do for any read API.
- `levh mcp profiles`, `levh mcp config`, the onboarding status/config responses, and `docs/mcp-client-config.md` now name the profile and state the boundary accurately: no token / wrong token / valid token is covered for read-only SSE, and the stdio black-box test proves a write call is refused.

### fix: warn when many stdio servers each hold a local embedder (#526)

- Every `levh mcp stdio` process builds its own engine through `engine_provider`, so with a local embedder each process loads its own copy of `all-MiniLM-L6-v2` — ~600 MB resident, 974 MB private after the first embed. A handful of agents each keeping a stdio session open pushes a small machine past its commit limit; the reporting box starved with 14 sessions at 89% commit charge. Sharing one model across stdio processes (the issue's main proposal) is a larger change, so this lands the narrow, verifiable half: `levh doctor` now names the footprint instead of leaving it to a post-mortem.
- New `server/core/process_inventory.py` counts live `mcp stdio` processes from the OS — `/proc/<pid>/cmdline` on Linux, `ps -Ao command=` on macOS/BSD, PowerShell's `Win32_Process.CommandLine` on Windows — because LEVH's own `agent_sessions` cannot see a stdio process that has not embedded *yet*, and that process is the next one to pay. A platform that cannot be read returns `None` (distinct from `0`), so a failed look is never reported as "no stdio servers".
- Doctor's new `Stdio embedder` check warns at `LEVH_DOCTOR_STDIO_WARN_THRESHOLD` (default 3) running stdio servers, but only when the *effective* embedder is local: `hash` and remote providers hold no per-process model, so the count is informational there and the check passes. The threshold is a documented knob (`.env.example`, `docs/configuration.md`), and a malformed value falls back to the default rather than failing the check.

### chore: bump opentelemetry-api for CVE-2026-114603

- `fastmcp` (a runtime dependency) pulls `opentelemetry-api`, pinned at 1.44.0, which the `pip-audit` CI gate now flags for CVE-2026-114603 (fixed in 1.45.1). The lock is regenerated so the audit job — which reads the committed lockfile, not the installed environment — stays green. No code depends on the package directly.

### fix: load the local embedder off the request path (#525)

- Constructing a `local`/`auto` embedder imported torch and built `all-MiniLM-L6-v2` inline — ~145 s of import plus ~9 s of model build, measured on the reporting machine. That ran on the *request path* (the `engine.embedder` property, reached by the first store/recall after a restart), so it blocked the event loop for roughly 2.5 minutes: HTTP requests hung, `levh doctor`'s 2 s probe timed out, the supervisor's `/api/health` probe missed, and an operator reasonably concluded the server was dead and restarted it — paying the same cost again. The second layer of #78, now with numbers.
- `Embedder` gains a `defer_local_load` construction mode: it resolves local availability cheaply (`local_embedder_available()`) and leaves the model unloaded, and a `warm()` coroutine loads it via `asyncio.to_thread`, coalescing concurrent callers on a lock. `engine.embedder` uses that mode, so building the instance never imports torch; the first `embed()` that beats startup warmup pays the load in a worker thread rather than on the loop.
- The server warms the embedder at startup in a background task (`_warm_embedder`), so the cost is usually paid before the first write arrives, and logs `warming local embedder in the background` / `embedder ready after Ns` — the machine-specific number a user needs in order to file this kind of report instead of guessing. `warm()` also records its own failures and degrades to hash, so the documented contract holds even if a load raises.
- New `embedder_state` (`ready` / `cold` / `warming` / `unavailable`) on `Embedder`, surfaced on `/api/health`, `/api/readyz` and `/api/config` (and typed in the dashboard, which badges a warming embedder on the Settings page). On readiness a `warming`/`cold` model is reported as a *reason*, never a 503: the server serves reads and writes while it loads, and a 503 would make an orchestrator restart a server that is doing exactly what it should.
- `levh doctor` constructs its embedder with `defer_local_load=True` too, so the check no longer pays the ~2.5-minute import it exists to explain, and its PASS line for a local model now says the model loads on first use.

### fix: state that consolidation permanently deletes the originals (#531)

- `consolidate_memories` / `consolidate_similar` described the originals as "preserved inside the consolidated memory's `metadata.consolidated_from` so nothing is lost — they can be recovered". They were not preserved: each original was hard-deleted (the same delete `forget` performs) from the `memories` table, the full-text index and the vector store, and only `id`, `created_at` and a one-way `content_sha256` digest survived. The recovery path the prose promised did not exist, so an operator could compress a cluster believing a backup was implicit and lose the text.
- The retention contract is now explicit and consistent across every surface that describes it: the engine docstring, the MCP tool description and result text, the route and request/response model docstrings (and therefore `openapi.json`), `docs/ARCHITECTURE.md` (new "Retention and deletion contract" table), `docs/mcp-tools.md`, `docs/api-reference.md`, and the dashboard's English and Turkish help text. Consolidation is an irreversible compression, not an archive: the digest proves which records were compressed and detects later tampering, but the text cannot be reconstructed from it. Take a backup (`create_backup` / `POST /api/v1/backup`, or `levh export-full`) first if the originals matter.
- The JSON response key `archived` is unchanged for backward compatibility, but its description now states that it counts permanent deletions, not retained records.
- `tests/test_consolidation.py` proves the contract against the store: no `memories` or `memories_fts` row for an original survives, no archive/trash table exists, the lineage digest matches the original bytes while the text is absent, and a dry run deletes nothing. A drift guard fails if any describing surface drops the contract or restores the withdrawn "nothing is lost" claim.

### fix: make the pip-debris recovery reachable without a working pip (#524)

- An interrupted `levh update` (a killed supervisor, a reboot, a locked file) can leave `~`-prefixed remnants in the interpreter's `site-packages`, which wedges `pip install`, `pip uninstall` and `pip show` in that interpreter — so the documented recovery step (a `pip install`) was itself blocked by the breakage. `levh doctor` already reported the remnants (with the move command) and `levh update` clears them before installing.
- `levh doctor --fix-debris` now performs that move itself: the remnants go to a `levh-pip-debris-backup-*` directory beside `site-packages`, nothing is deleted, and the report names where they went. This needs no working pip, which is the point.
- Documented in `docs/installation.md` ("pip is wedged after an interrupted update") and `docs/cli.md`.
### fix: surface a stalled auto-update instead of only logging it (#522)

- The supervisor skipped an update it could not apply safely (a checkout on another branch, local edits, a diverged history) and recorded that only in its own log, so the server ran an increasingly stale commit while `/api/health`, `levh doctor` and the dashboard all reported healthy. Each cycle is now written to `update-state.json` in the supervisor log directory and read back by every surface.
- `/api/health` and `/api/readyz` carry an `auto_update` block (`present`, `status`, `behind`, `reason`, `action`, `needs_attention`, `stale`, `checked_at`). A skip adds a `not_ready` reason to `/api/readyz` — the server still serves reads and writes, so it is a reason, not a 503.
- `levh doctor` reports the state (PASS / WARN) with the command that resumes updates, and treats a never-run supervisor as normal rather than a fault.
- `levh update` no longer refuses every off-branch checkout: when the current branch has no work of its own (its tip is an ancestor of upstream, and it does not track its own remote), the fast-forward runs and moves the branch pointer with HEAD. A detached HEAD or a branch tracking its own upstream still refuses, with the branch named in the reason.
- The dashboard Settings page gained an Auto-update section that names the skip and the command that fixes it.

### fix: report the source of the effective embedder mode and env-over-config conflicts (#523)

- A process environment variable silently outranks `.stackmemory/config.json`, so an operator who edited the file back to `auto` after the #78 workaround saw no change and no explanation — `EMBEDDER_MODE=hash` was winning. `GET /api/config` now carries `embedder_mode_source` (the env var, config path, default or explicit argument that supplied the mode) and `env_overrides` (every setting where an env var overrode a *different* file value).
- `levh doctor` names the layer that supplied the embedder mode and warns (WARN, exit 1) when an env var disagrees with a conflicting config value, with the fix in the line.
- The Settings page shows the source under the embedder value and a warning banner listing each env-over-config override.
- The precedence itself is unchanged; this only makes the winning layer visible.

### fix: report the embedder fallback everywhere readiness can be read (#519)

- A server whose config asked for `auto` could silently run the non-semantic hash embedder while `/api/readyz` answered `ready` with `reasons: []`. The engine creates its embedder lazily, so a probe arriving before the first store/recall had nothing to inspect and readiness and `/api/config` reported the *requested* mode as if it were effective. A model-free probe (`probe_embedder_status`) now resolves the same question without importing torch or loading a model, so a would-be hash fallback is visible from the first poll, with the reason recorded.
- The Ollama degrade path set no reason at all; it now records why and emits one warning line, matching the local-model path. The probe's warning is emitted once per distinct reason per process, so a 30 s healthcheck poll cannot turn the report into a log flood.
- An explicit `hash` request stays a choice, not a fallback: it reports ready with no reason.

### fix: answer `/health` and name unknown paths in the log (#520)

- Something polled `/health` and every request answered 404, invisibly: the access log recorded the status but never the reason. `/health` is now an alias of the `/api/health` liveness report (kept out of the OpenAPI schema, where `/api/health` stays the one published path), so a monitor that reaches for the conventional path gets a real answer instead of a 404 that looks like a dead server.
- A middleware report names any path that matched no route, rate-limited per path and excluding the two legitimate 404 shapes (a dashboard asset miss from a stale build, and a route answering its own 404 for a missing resource). The report carries the request id. Successful `/health` polls join `/api/health` in the access-log filter, so the 404 storm cannot come back as a 200 storm.

### fix: clean up pip rename debris in install and update, and report it (#521)

- An interrupted install left `~`-prefixed remnants in `site-packages`; pip reads them as invalid distributions, so the whole interpreter's pip wedges — install, uninstall and show all fail — and nothing said why. `levh update`'s install path moves the remnants aside first, into a backup directory beside `site-packages` (never deleted: a remnant may be the only copy of what it holds), so an install no longer walks into the wedge it is meant to fix.
- When a remnant cannot be moved (permission, a process holding the file), the warning on stderr names each directory with the reason and prints the recovery command instead of leaving the tree silently wedged; a failed install also names any debris pip created on the way out.
- `levh doctor` reports debris as a failing check with the same recovery command, so the wedge is visible before anybody runs pip.

### fix: restart a flapping server instead of resetting the miss count on one good probe (#514)

- The supervisor only restarted after ten consecutive missed health probes, and a single good probe zeroed the count, so a half-alive server flapping 6 missed / 1 ok was never restarted. It now keeps a sliding window of the last 10 probes and restarts when 6 of them were missed.
- A run of misses with no good probe is RAM-thrash slowness and keeps the 10-consecutive patience; the window rule needs at least one good probe among the recent ones.

### feat: DeepSeek Harness plugin for guard checks, memory ask, and team decisions (#515)

- Added `integrations/dsh-plugin/levh-reasoner/`, a dependency-free DeepSeek Harness (DSH) plugin that registers four agent tools over the existing REST API: `levh_guard_check` (advisory guard check before a risky action), `levh_ask_memory` (cited answers from the store), `levh_decide` (deterministic weighted-criteria scoring recorded to `team/decisions`, with later conflicting decisions surfaced as contested), and `levh_decision_conflicts` (open-conflict scan). No `server/` changes.
- Optional row config: `baseUrl` (default loopback `http://127.0.0.1:8000`), `defaultProject`, `agentName`, `timeoutMs`, and `token` for `LEVH_TOKEN`-protected installs.
- Documented in `docs/dsh-plugin.md` and `integrations/dsh-plugin/README.md`.

### feat: Cognition Engine plugin and a preflight-ask decision flow (#517)

- Added `integrations/dsh-plugin/cog-engine/`, a dependency-free DSH plugin with eight deterministic cognitive tools: `cog_think` (dual-process router mandating a deliberation protocol), `cog_deduce` (forward chaining with a proof trace and paraconsistent contradiction detection), `cog_hypothesize` (Bayesian hypothesis testing with flip analysis), `cog_deliberate` (pruned thought tree with near-duplicate detection), `cog_decide` (decisions under uncertainty with risk profiles, regret, and dominance), `cog_bias_check` (deterministic bias scan with debiasing actions), `cog_analogize` (structure mapping with transfer hypotheses), and `cog_reflect` (learning loop that stores a structured lesson into memory with error-scaled importance). Only `cog_reflect` touches LEVH; the rest are pure computation.
- `levh_decide` now runs a preflight flow: before recording, it asks `POST /api/v1/ask` about the decision question and cites the prior context in the recorded rationale (opt out with `preflightAsk: false`).
- Documented in `docs/cog-engine.md`, `docs/dsh-plugin.md`, and `integrations/dsh-plugin/README.md`.

## 2.35.0

### Upgrade notes

- **Windows users: upgrade.** `levh serve` could stay running while refusing every connection after one client dropped mid-accept (`WinError 64`), so every agent saw `ECONNREFUSED` until a manual restart. Fixed below; `uvicorn>=0.36` is now required.
- **Removed:** the demo-data feature — `levh seed-demo`, `levh remove-demo`, `setup --demo` / `--real`, `POST /api/seed-demo` and `POST /api/onboarding/remove-demo`. Scripts that call them must drop those calls; `levh setup` now always prepares an empty store.
- **New, opt-in:** `python -m server.supervisor` keeps a git-checkout install running and fast-forwards it to `main` every 6 hours (`LEVH_AUTO_UPDATE_HOURS`, `0` turns it off). Nothing changes unless you start it.

### feat: `levh update` and a supervisor that keeps the server up and current

- `levh update [--check] [--remote origin] [--branch main] [--json]` fast-forwards the git checkout LEVH runs from. It refuses a tree with local edits to tracked files, another branch, a history upstream does not contain, or a directory that is not the checkout root (a wheel install nested in a versioned home directory is never "updated"). When `pyproject.toml` or `uv.lock` changed it reinstalls the checkout (pip, or `uv pip` in a uv environment without pip) and rolls back with `git reset --keep` if that fails. Git runs with prompts disabled and every call has a deadline that kills the whole process tree, so an unattended run cannot hang on a credential prompt.
- `python -m server.supervisor` runs `levh serve` as its child and restarts it when it exits (with crash-loop backoff), when the port actively refuses while the process lives (the Windows listener loss), or after ten failed health probes past a ten-minute boot grace. It adopts, and never kills, a server it did not start. A lock file keeps one copy, so a logon task can launch it every few minutes. Every `LEVH_AUTO_UPDATE_HOURS` (default 6, `0` off) it checks for an update and, only when behind, stops the server, updates, and starts it again. Health probes go to loopback for wildcard binds and bypass any HTTP proxy. See `docs/installation.md`.

### fix: keep the Windows listener alive after a client drops mid-accept

- On Windows `levh serve` ran on uvicorn's default `ProactorEventLoop`, whose accept loop closes the listening socket on the first `OSError` from `AcceptEx`. `WinError 64` ("the specified network name is no longer available") is raised whenever a client resets its connection before it is accepted — routine for MCP clients that time out and retry — so after one such drop the process kept running but refused every connection, and every agent saw `ECONNREFUSED` until someone restarted it. `levh serve` now passes uvicorn a `SelectorEventLoop` factory on Windows (`server/core/event_loop.py`); other platforms keep uvicorn's default. Observed on CPython 3.12.10 in production (`Accept failed on a socket ... WinError 64` in the server log, then no listener) and reproduced on 3.13.13: 20 reset connections kill the proactor listener, the selector listener keeps serving. `tests/test_serve_event_loop.py` replays that scenario on both loops (the proactor half only on Windows, as a canary for a CPython fix).
- The `uvicorn` floor rises from `>=0.30` to `>=0.36`: custom loop factories (`Config.get_loop_factory`) arrived in 0.36, and an older uvicorn would fail to start `levh serve` on Windows with this change.
- Running `uvicorn server.api:app` by hand on Windows still gets the proactor loop; pass `--loop server.core.event_loop:selector_event_loop`.

### feat: remove the demo-data feature

- Dropped the demo corpus and its whole surface: `server/core/demo_data.py`, `MemoryEngine.seed_demo`, `MemoryOnboardingMixin`'s demo helpers, `POST /api/seed-demo`, `POST /api/onboarding/remove-demo`, the `levh seed-demo` / `levh remove-demo` commands, `setup --demo` / `--real` (setup now always prepares an empty store), the `seed_demo_completed` dogfood event, and the dashboard's "Load demo data" / "Remove demo data" onboarding buttons. Onboarding readiness is now a single path: store a real memory and connect an MCP client.
- The read-only public-instance boundary (`LEVH_PUBLIC_DEMO`) is unrelated and unchanged.

### fix: keep the memory drawer and the quick-add FAB clickable

- The memory detail drawer rendered inside `<main class="relative z-10">`, a stacking context that sits below the sticky header (`z-30`). Its own `z-50` could not escape it, so the header — and its Quick-capture link — painted over the drawer and swallowed clicks on Pin, Delete and Close. It is now portalled to `document.body`, which is what makes those controls reachable; `memory-detail-drawer.test.tsx` asserts the portal so a future edit cannot quietly drop it.
- The librarian widget's FAB is `position: fixed` with `z-index: 99999` and was pinned to the same corner as the dashboard's quick-add FAB. Every click on "Add new memory" landed on the librarian button and opened its chat instead, so the quick-capture dialog never appeared. The widget FAB now sits above the quick-add one (`bottom: 96px`, `80px` on narrow screens), and `buttons.spec.ts` fails if the two overlap again.

### perf: stop the model-free interference scan from freezing the event loop (#505)

- In `hash` embedder mode `_interference_candidates` scores a new memory against every stored one, and each comparison scanned the full content vocabulary of both texts with `_stem_matches`. On a store of ~500 source documents (avg 16 KB) one `store()` spent 47 s on the event loop, so an auto-feed ingest pinned a CPU core and the dashboard stopped answering. `similarity_expanded` now indexes the content words by their `_MIN_STEM_LENGTH` opening prefix, so a term only compares against the words that can actually share its stem. The filter is exact — every comparison the flat scan would have made still runs — and a full scan drops from ~4.2 s to 0.09 s (~43×). Scores are bit-identical: differential fuzzing over 10 000 random pairs (Turkish text, short tokens, random synonym expansions) found no difference.

### fix: serve the complete dashboard export, not a stale bundle-less one (#507)

- `_dashboard_dir` accepted any candidate with an `index.html` and an `_next/static` directory. A checkout that built the export once keeps that `_next` beside *newer* committed HTML, so the referenced content hashes are gone: `/` answered 200 while the chunks 404'd and React never hydrated, and routes whose chunk was missing rendered "Something went wrong" — the dashboard's buttons did nothing because the page never came up. `_missing_dashboard_assets` now reads every HTML file in a candidate and confirms each referenced `_next/static` bundle is present; only a complete export is chosen, and the packaged `server/dashboard` (which always ships its bundles) is served instead of the partial one. `frontend/e2e/start-server.sh` runs the same check before deciding whether to rebuild.

### fix: stop the conflict list from 500ing on a concurrent rebuild

- `insert_conflict_if_absent` now uses `INSERT OR IGNORE` instead of a read-then-insert. Two freshness reads can each trigger a derived-state rebuild at once (only the background pass is coalesced), and the check-then-insert race let both see a candidate pair as absent and then collide on its primary key. The loser raised `UNIQUE constraint failed: memory_conflict_candidates.id`, turning `/api/conflicts` into a 500 that the dashboard's Conflicts page hit on load. The observable contract is unchanged: an existing row — any status — is left untouched.

### fix: make the dashboard's Copy buttons work outside localhost

- Added `copyText` (`frontend/src/lib/clipboard.ts`): it prefers `navigator.clipboard.writeText` and falls back to a hidden-textarea `execCommand("copy")` when that API is missing (a plain-HTTP LAN origin) or rejects the write (`NotAllowedError`). The Settings, Projects and Onboarding copy buttons now report success truthfully instead of throwing and silently doing nothing.

### fix: serialize explicit write transactions against a derived-state rebuild

- Every write path shares one aiosqlite connection, and a derived-state rebuild pass holds an implicit transaction open between its first `DELETE` and its commit. A hard-delete or a snapshot restore issuing `BEGIN IMMEDIATE` in that window raised `sqlite3.OperationalError: cannot start a transaction within a transaction`. The startup warm task added in #503 made a background pass overlap a request's transaction routine, so the failure moved from rare to about one run in three. `Database.transaction` now holds a `write_lock` across an explicit transaction, and the rebuild holds the same lock for its whole pass, turning the interleave from a race into an invariant. The retry backoff sleep stays outside the lock, so a failing pass cannot hold writers off for the backoff duration.

### fix: stop a pre-restore safety backup from deadlocking a derived-state rebuild

- `create_safety_backup` now takes `write_lock` for the duration of the SQLite online backup. `Connection.backup` is queued on the shared connection like any other statement, but its worker-thread call retries in 250 ms sleeps until SQLite reports it done, so it can outlive the statements queued around it. A backup queued while a rebuild held `write_lock` sat *ahead* of the rebuild's own queued commit, and neither could run: `/api/restore` wedged forever with no error and no timeout. A `replace` restore takes the backup on its way into the same transaction, so the two are exactly the paths that meet.

## 2.34.0

### federation: bring the dashboard into the pull-first transport (#498)

- Added `POST /api/v1/federation/pull` — the server-side twin of the `federation-pull` CLI command. Fetches one signed envelope from an explicit peer URL, verifies it locally with `LEVH_FEDERATION_KEY_PATH` (the key never leaves the server), and admits its memories through the existing admission gate. CLI security contracts carried over verbatim: token auth requires HTTPS on remote peers, no redirects, optional `expected_node_id` pin, verification completes before any write.
- Added a Settings → Federation dashboard card: peer URL + optional expected-node inputs, a pull button, verified-envelope provenance and the admission-gate counter grid (imported / redacted / duplicates / held / errors). Full TR/EN i18n.
- The dashboard endpoint builds its request URL only from an operator-approved `LEVH_FEDERATION_PEERS` allowlist — a browser session can never point this server at an arbitrary host (SSRF boundary, CodeQL-flagged and fixed before merge).
- Documented the new route in the API reference so the docs-match-code guard stays green.

### chore: prune unused frontend components and stale automation prompts (#496, #497)

- Removed five dead frontend components (fading-memories, memory-result-card, three unused ui primitives) and two stale LEVH automation prompt files; no behavior change.

## 2.33.0

### fix: anchor the antonym conflict signal to a shared topic

- Bare antonym words ("keep" in one memory, "drop" in another) no longer open a conflict candidate on their own: the antonym signal now also requires a shared topic term in both texts, mirroring the decision-conflict lane.
- Same-subject opposition ("keep the cache table" vs "drop the cache table") still fires; unrelated passages stay silent.
- The next conflict rescan automatically prunes open noise rows that no longer fire; reviewed verdicts are never reset.

### federation: add explicit pull-first peer transport (#484)

- Added a source endpoint that serves the existing signed B0 federation envelope using configured node identity/signing key and the normal API authentication boundary.
- Added `levh federation-pull` for explicit receiver-initiated exchange: optional token-file authentication, no redirect following, HTTPS required when sending a token to a remote peer, signature/node verification before opening the local store, and admission-gated import.
- Kept federation transport deliberately narrow: no background polling, push, CRDT/shared store, or automatic conflict merge.

### federation: prove cross-instance recall quality (#488)

- Added a two-instance quality proof: a signed peer envelope imported through the verified boundary is recallable on the receiver, decays on the receiver's clock (pin cleared, counters reset, access time re-stamped), and never displaces a pinned local memory.
- Exposed the proof as a content-free `federation` section in the offline evaluation report (`levh eval run`).


### feat: add the memory assistant chat

- Added `/assistant`, an embedded Opengeni chat that answers from the local store: the proxy recalls memories for each message, attaches them as model context, and the agent cites what it used.
- Implemented Opengeni's session-proxy contract for the FastAPI backend so the organization key stays server-side and the browser only talks to `/api/opengeni/*`.
- Chats use an installation-scoped upstream identity, the agent has no workspace tools, and recall is read-only with `reinforce=False`.
- Forwarded only the conversation surface and kept uploads, artifacts, voice, model selection, forensic reads, and cancel disabled.
- The assistant stays off until `LEVH_OPENGENI_API_KEY` is configured; its UI copy now ships in both English and Turkish.


### continuity: lock client delivery channels to runtime registries (#486)

- Added a code-backed client × channel matrix for stderr emission, native session-start hooks, and the MCP continuity tool/start directive.
- Added a drift test that derives the matrix from the MCP platform registry, native hook registry, minimal tool tier, and shared MCP instruction.
- Corrected README claims so only Claude Code is described as having an installer-owned native SessionStart hook; stderr emission is no longer presented as proof of client consumption.


### i18n: ship Turkish UI locale and switcher (#481)

- Added a complete Turkish catalogue in `frontend/src/lib/i18n/tr.json`, kept `en` as the default/fallback locale, and added parity coverage so both catalogues carry the same keys and interpolation variables.
- Added an English/Türkçe header switcher backed by `localStorage` key `levh_locale`; the selection survives reloads and updates the document language without adding locale route segments or request-time negotiation.
- Kept the static export architecture unchanged and added unit/E2E coverage for Turkish translation, fallback, persistence, and reload behavior.


### docs: reconcile frontend i18n rollout status (#479)

- Updated the internal roadmap to record that English-copy extraction is complete through #478 while the multi-language report item remains open because only `en` ships.
- Updated the i18n design record so the sequencing/status text matches the completed surface rollout and points the next product step at a second locale plus switcher/persistence.


### i18n: make build-time metadata server-safe (#477)

- Split pure catalogue translation into `src/lib/i18n/translate.ts` so build-time/server code can translate without importing the client hook.
- Kept `@/lib/i18n` compatible by re-exporting `translate` and `DEFAULT_LOCALE`, while `useT()` remains client-only.
- Routed root layout title, description, and application name through the catalogue; its UI-string ratchet drops from 4 to 1, leaving only the technical `afterInteractive` Script strategy token.
- Added coverage for the server-safe metadata path and updated the i18n design record.


### i18n: move Memory Detail Drawer copy into the catalogue (#475)

- Drawer actions/accessibility, trust, retention, metadata, score-breakdown, chart-tooltip, formula, and related-memory copy now resolve through `useT()`.
- Dynamic memory/trust/score/relationship values remain runtime data; the UI-string ratchet for `src/components/memory-detail-drawer.tsx` drops from 75 to 11, leaving only technical locale/date-format, keyboard-navigation, and chart/style detector residuals.


### i18n: move onboarding empty-state copy into the catalogue (#473)

- Onboarding setup, demo, real-memory, MCP, dogfood, readiness, terminal, status, confirmation, label, and accessibility copy now resolves through `useT()`.
- Dynamic server values remain runtime data; command snippets remain technical literals. The UI-string ratchet for `src/components/onboarding-empty-state.tsx` is provisionally tightened from 44 to 2.


### i18n: move the Projects page into the catalogue (#471)

- Projects page/empty-state/dialog/action/help/error/count/date copy now resolves through `useT()`.
- Project names, context filenames/content, format names, internal sentinels, locale/key identifiers, MIME values and CLI/MCP commands remain runtime/technical data; the UI-string ratchet for `src/app/projects/page.tsx` drops from 43 to 7, leaving only technical/internal detector residuals.


### i18n: move the Visualize insights page into the catalogue (#469)

- Insights/trust copy, chart titles/subtitles, chart series display names, empty/loading states, memory layer labels, durability bucket labels, and project/date fallbacks now resolve through `useT()`.
- API values, trust enum values, chart field keys, and Recharts configuration remain runtime/technical data. The UI-string ratchet for `src/app/visualize/page.tsx` drops from 39 to 12, leaving only Recharts/style/configuration detector false positives.


### i18n: move the Home dashboard into the catalogue (#467)

- Home hero/status copy, metric cards, recent-memory labels, knowledge/network panels, briefing copy, conflict/review signals, empty states, and relative-time copy now resolve through `useT()`.
- Memory/entity/project/source/status values and API data remain runtime data; locale/formatting enum tokens remain technical. The UI-string ratchet for `src/app/page.tsx` drops from 39 to 0.


### i18n: move the Memories page into the catalogue (#465)

- Memories page/search/filter/empty-state/edit-dialog/action/relative-time/delete-confirm copy now resolves through `useT()`.
- Memory/project/source/tag/session values and enum values remain runtime data; locale and non-UI diagnostics remain technical. The UI-string ratchet drops from 38 to 3, leaving only technical locale/diagnostic/class-token residuals.


### i18n: move Connectors settings into the catalogue (#463)

- Connector descriptions/categories, server-offline guidance, upload/import/sync result copy, field/action labels, and sync-history copy now resolve through `useT()`.
- Connector ids, config keys, path/file examples, commands, job/status enums, locale ids, and API values remain technical/runtime data; the UI-string ratchet entry for `src/app/settings/_sections/connectors.tsx` drops from 34 to 2, leaving only the technical `levh serve` command and `en-GB` locale literal.


### i18n: move Memory Quick Add into the catalogue (#461)

- Memory Quick Add template labels/prompts/examples, dialog/accessibility copy, capture fields, pin/action copy, and fallback error now resolve through `useT()`.
- Template ids/tags, source/memory-type values, hash target, and keyboard event keys remain technical/runtime data; the UI-string ratchet for `src/components/memory-quick-add.tsx` is provisionally tightened from 30 to 2 for the two `Enter` key literals.


### i18n: move the Mistake Guard page into the catalogue (#459)

- Guard heading/subtitle, refresh/error/empty states, rule/incident headings and counts, task labels, severity display/filter labels, empty-filter copy, and table headings now resolve through `useT()`.
- `record_mistake` remains a technical tool identifier and rule/violation/project/source/tool/date values remain runtime data; the UI-string ratchet entry for `src/app/guard/page.tsx` drops from 20 to 0.


### i18n: move the Agents page into the catalogue (#457)

- Agents loading/headings, stat labels/help, relative-time copy, breakdown counts, activity/checkpoint empty states, project/connectivity/status copy, and connection/session counts now resolve through `useT()`.
- Agent names, API routes, icon-map keys, project/checkpoint/runtime values remain technical/runtime data; the UI-string ratchet for `src/app/agents/page.tsx` is provisionally tightened from 20 to 1 for the non-UI console diagnostic.


### i18n: move the People page into the catalogue (#455)

- People list/detail headings, summaries, search, empty-state guidance, memory counts, last-seen copy, ask action/fallback, and detail headings now resolve through `useT()`.
- Dynamic person/memory/email/date/source values remain runtime data; the UI-string ratchet for `src/app/people/page.tsx` is tightened from 19 to 5, leaving three connector identifiers and two source-normalization literals.


### i18n: move the Findings page into the catalogue (#453)

- Findings tabs, heading/subtitle, refresh/empty state, occurrence/timeline/note copy, note placeholder, and review/delete actions now resolve through `useT()`.
- Finding title/detail/source/status/severity/category/timestamps remain runtime data; the UI-string ratchet entry for `src/app/findings/page.tsx` drops from 19 to 0.


### i18n: move Server Configuration into the catalogue (#449)

- Server Configuration labels, units/state copy, and explanatory prose now resolve through `useT()`.
- Server values, mathematical notation, dimension suffix, `.env`, and environment-variable identifiers remain technical/runtime data; the UI-string ratchet for `src/app/settings/_sections/server-configuration.tsx` drops from 17 to 4.


### i18n: move Data Management into the catalogue (#448)

- Data Management actions, descriptions, import/export alerts, dedupe/consolidation results, fallback errors, and help copy now resolve through `useT()`.
- Export format enum values, MIME type, generated filenames, and server-provided errors remain technical/runtime data; the UI-string ratchet entry for `src/app/settings/_sections/data-management.tsx` drops from 17 to 0.


### i18n: move the Sessions page into the catalogue (#446)

- Sessions heading/subtitle, create-session placeholder, empty state, memory/start/end copy, summary results, action labels, and accessibility title now resolve through `useT()`.
- Session names/status/data, the `create_session` MCP tool name, keyboard event key, and locale identifiers remain runtime/technical data; the UI-string ratchet for `src/app/sessions/page.tsx` is tightened from 17 to 4, leaving the technical `create_session` tool name, `Enter` event key, and two `en-GB` locale literals.


### i18n: move the Graph page into the catalogue (#442)

- Graph list/detail headings, relationship-map accessibility/help copy, counts/status copy, reindex controls, and empty states now resolve through `useT()`.
- Dynamic entity names/types/counts/dates and memory/source values remain runtime data; the UI-string ratchet entry for `src/app/graph/page.tsx` drops from 17 to 3, leaving only technical/class-name detector residuals.


### i18n: move the Conflicts page into the catalogue (#439)

- Conflicts heading/subtitle, refresh/detect controls, empty state, confidence/source labels, unknown-source fallback, and all review action labels now resolve through `useT()`.
- Dynamic conflict data and action/status values remain runtime/technical data; the UI-string ratchet for `src/app/conflicts/page.tsx` drops from 17 to 0.


### i18n: move Connect Client setup copy into the catalogue (#437)

- Connect Client title/description, copy-button states, install-path label, config-location lead-in, and CLI-alternative lead-in now resolve through `useT()`.
- Client/product names, config paths, card initials, generated MCP JSON and displayed CLI command remain technical/brand data; the UI-string ratchet for `src/app/settings/_sections/connect-client.tsx` drops from 15 to 8.


### i18n: move the Review page into the catalogue (#435)

- Review heading/subtitle, refresh/empty states, retention and recall-review summaries, and all review action labels now resolve through `useT()`.
- Review action enum values and dynamic memory/project/reason data remain runtime/technical data; the UI-string ratchet for `src/app/review/page.tsx` drops from 15 to 1, leaving only the technical `connector:` source prefix.


### i18n: move the Organizations page into the catalogue (#433)

- Organizations list/detail headings, summaries, search, empty-state guidance, count copy, and last-seen copy now resolve through `useT()`.
- Dynamic organization/person/memory/domain/date/source values remain runtime data; the UI-string ratchet for `src/app/organizations/page.tsx` drops from 15 to 1, leaving only the technical `connector:` source prefix.


### i18n: move Recall Quality copy into the catalogue (#431)

- Recall Quality title, explanatory copy, hash-mode warning, benchmark action, and fallback error now resolve through `useT()`.
- Standard benchmark identifiers stay technical literals; the UI-string ratchet for `src/app/settings/_sections/recall-quality.tsx` drops from 12 to 7, leaving `hit@1`/`hit@3`/`hit@5` label+result-key pairs and `MRR`.


### i18n: move the Meeting Prep page into the catalogue (#429)

- Meeting Prep heading, explanatory copy, search controls, empty-state guidance, people interaction copy, and section headings now resolve through `useT()`.
- API-provided meeting, person, commitment, decision, date, project, and reason values remain dynamic data; the UI-string ratchet entry for `src/app/meeting-prep/page.tsx` drops from 12 to 0.


### i18n: move the Command Palette into the catalogue (#427)

- Command Palette title, accessible search label, placeholder, live-region search/result status, error copy, and empty states now resolve through `useT()`.
- Dynamic memory content/project values remain API data; the UI-string ratchet for `src/components/command-palette.tsx` drops from 10 to 3, leaving only the technical keyboard-event key names (`ArrowDown`, `ArrowUp`, `Enter`).


### Federation B0 provenance and admission proof (#425)

- Signed federation imports now stamp verified node, algorithm, and envelope timestamp provenance onto every candidate after signature verification, overwriting sender-supplied federation metadata.
- Admitted and review-held peer memories retain the verified provenance; rejected candidates do not persist.
- A deterministic single-bundle regression covers admit, reject, and review-held paths through `import_memories_gated`, completing the offline B0 proof without adding network transport.


### Feature: deliver the continuity-start directive through MCP instructions (#423)

- Stdio and SSE now publish one shared MCP server instruction asking clients to call `get_continuity_brief` before work begins; the tool is present even in the minimal profile.
- Black-box protocol tests pin the instruction on both transports. Existing stderr auto-brief/hints remain fallback channels, and no polling tool is added.
- The continuity plan records A2 option 2 as landed; the roadmap now leaves only the client × transport inventory reconciliation (A0) open in this workstream.


### Feature: pull-on-demand Slack channel history connector (#421)

- New `slack` connector validates a bot token with `auth.test`, pulls explicit channel IDs through cursor-paginated `conversations.history`, and reuses the existing admission-gated sync/background-job pipeline.
- A conservative 15-message page size and global `max_messages` bound keep runs predictable across Slack distribution tiers; optional `oldest` narrows the history window. Thread expansion is intentionally left out of this first slice.
- Slack message memories preserve channel/user/thread/team/timestamp provenance and an ISO `captured_at`; request-shape, pagination, auth failure, channel iteration, and bounds are covered offline with `httpx.MockTransport`.


### i18n: move the Ask Your Memory panel into the catalogue (#417)

- Ask Your Memory title, input/action copy, example prompts, fallback error, and grounded-source count now resolve through the existing `useT()` catalogue path.
- API-provided answer and source content remain dynamic data; the UI-string ratchet entry for `src/components/ask-panel.tsx` drops from 10 to 0.


### i18n: move the Decisions page into the catalogue (#415)

- Decisions page title, explanatory copy, range labels, and empty state now resolve through the existing `useT()` catalogue path.
- Decision/project/source data stays dynamic; the UI-string ratchet for `src/app/decisions/page.tsx` drops from 10 to 2, leaving only the technical `connector:` prefix and the single-token `hover:bg-accent` class false positive.


### i18n: move Privacy & Redaction settings into the catalogue (#413)

- Privacy & Redaction title, explanatory copy, actions, confirmation, counters, and runtime result/error messages now resolve through the existing `useT()` catalogue path.
- Server-provided secret types and previews remain dynamic data; the UI-string ratchet entry for `src/app/settings/_sections/privacy-redaction.tsx` drops from 10 to 0.


### i18n: move Trust & Provenance settings into the catalogue (#411)

- Trust & Provenance title, explanatory copy, action/counter labels, fallback errors, and source fallback copy now resolve through the existing `useT()` catalogue path.
- Server-provided trust labels remain dynamic data; the UI-string ratchet entry for `src/app/settings/_sections/trust-provenance.tsx` drops from 9 to 0.


### i18n: move Backup & Restore settings into the catalogue (#409)

- Backup and restore headings, help text, fields, actions, warnings, and runtime result/error messages now resolve through the existing `useT()` catalogue path.
- The UI-string ratchet entry for `src/app/settings/_sections/backup-restore.tsx` drops from 11 to 0.


### i18n: move Admission Gate settings into the catalogue (#407)

- Admission Gate title, help copy, input placeholder, action label, fallback error, and redacted-preview label now resolve through the existing `useT()` catalogue path.
- The UI-string ratchet entry for `src/app/settings/_sections/admission-gate.tsx` drops from 6 to 0.


### i18n: move File Import settings into the catalogue (#405)

- File Import headings, help text, project field copy, action copy, and runtime success/error messages now resolve through the existing `useT()` catalogue path.
- The UI-string ratchet entry for `src/app/settings/_sections/file-import.tsx` drops from 5 to 0.


### i18n: move the Daily Briefing page into the catalogue (#403)

- Daily Briefing headings, empty states, and explanatory copy now resolve through the existing `useT()` catalogue path.
- The UI-string ratchet for `src/app/briefing/page.tsx` drops from 12 to 2; the two remaining hits are the technical `connector:` prefix, not rendered copy.


### Fix: isolate the doctor live probe from ambient servers (#389)

- Two doctor tests failed whenever a live server answered on a fallback port:
  pointing the configured port at silence (`API_PORT=1`) was not enough,
  because the probe also tries 8000/9000 and trusts whoever answers. On a
  machine running `levh serve` that made the verdict depend on ambient port
  state — flaky locally, green in CI, exactly where the suite is trusted most.
- `LEVH_DOCTOR_NO_LIVE_PROBE=1` now makes the probe return `None` so argv and
  config decide. Tests asserting the no-server path set it; the two tests that
  exercise the probe itself keep spinning their own server. `docs/testing.md`
  gains the failure as trap 6.

### Fix: stop treating wall-clock strings as exact ordering keys (#379)

- The suite was recorded as "order-dependent"; it is not. There is no shared
  state leaking between tests, and a single file fails in isolation. The real
  cause is wall-clock resolution, and it exposed a genuine data-correctness bug.
  Windows CPython builds `datetime.now()` on `GetSystemTimeAsFileTime()`, whose
  granularity is 15.625 ms — measured on a stock Windows interpreter: 4000
  consecutive `now()` calls return only 2 distinct values. `created_at`,
  `valid_from` and `superseded_at` are that string, and three places used them
  as *exact* ordering or boundary keys. Linux CI hands out microsecond
  timestamps, so the whole class stayed invisible exactly where the suite is
  trusted most.
- `auto_checkpoint`'s delta cursor is a rowid watermark now, not a timestamp:
  `memories_after_rowid` (`server/core/db/memories.py`, exposed as
  `EpisodicMemory.get_after_rowid`) pages on `rowid`, the store's own insertion
  sequence. Insertion order is exact on every platform and needs no clock at
  all. The old `created_at > cutoff` comparison dropped the second write of a
  tick, so the pass reported "nothing new" while a memory sat unsummarized.
- Checkpoint reads order by `created_at DESC, rowid DESC`, so a tie is broken
  by insertion order instead of by luck: two checkpoints written inside one
  tick carry the same `created_at`, and `ORDER BY created_at DESC LIMIT 1`
  returned whichever row SQLite happened to visit first — typically the
  *older* one, so "latest checkpoint" silently meant "oldest in the tick".
- A retirement can no longer close an empty validity window:
  `_retirement_instant` (`server/core/engine/write.py`) guarantees `valid_to`
  is strictly after `valid_from`, nudging the close one microsecond past the
  open when the clock cannot separate them. The window is half-open
  (`[valid_from, valid_to)`), so an equal pair was an *empty* interval: every
  read — the SQL `valid_to > ?` filter and recall's `end <= as_of` predicate —
  hid a row that was retired into a window no point-in-time read can land in.
  That is data loss, not a flaky assertion.
- `tests/plugins/coarse_clock.py` is a pytest plugin that quantises
  `datetime.now()` to the Windows tick, so this failure class is exercised on
  every interpreter. `lock` mode (`--coarse-clock=lock`) pins one tick per
  test and is deterministic and strictly stronger than a real Windows
  interpreter; `floor` mode is faithful to the machine. It is loaded
  explicitly, not into the default suite, and the CI `coarse-clock` job runs
  the suite under it in lock mode.
- Covered by new tests in `test_auto_checkpoint.py` and
  `test_superseded_demotion.py` — the two-writes-in-one-tick delta, the
  latest-checkpoint tie-break, the boundary rule with the clock injected, and
  the empty-window case proving both read surfaces still find a retired fact
  at the instant its window opened — plus a `frozen_clock` fixture for tests
  that must not depend on the clock advancing.

### Perf: model-free ingest tokenizes each text once, not once per comparison

- The model-free interference scan compares a new memory's words with *every*
  stored memory of the project, and it re-tokenized both sides of every pair:
  `mutual_similarity` calls `similarity` in both directions and each direction
  tokenizes its two arguments, so one admit into a store of N rows cost about 4N
  regex scans. Measured with `scripts/benchmark_lexical_interference.py` on a
  throwaway store: a 25-store batch at N=1000 performed 101,200 tokenizations
  before and 1,025 after (98.7x fewer); one warm store at N=1000 performed 4,100
  before and 1 after. At N=200 the batch went 21,200 to 225 (94x).
- `lexical.terms` now memoizes tokenization (`_content_terms`, an `lru_cache` of
  8192) and still returns a fresh set per call, so a caller that mutates the
  result cannot poison the cache. Tokenization is a pure function of the text —
  the word pattern and the stopword set are module constants nothing mutates —
  so no token, and therefore no score, changes.
- Wall time for the same batch fell from 5.12 s to 3.82 s at N=1000 and 0.71 s
  to 0.54 s at N=200 on a machine concurrently running a large ingest, i.e.
  about 1.3x. What is left is the scan's own comparison loop, and the batch is
  still ~O(N) per item: the candidate scan itself is unchanged, so bulk ingest
  stays quadratic in the number of comparisons. Cutting the asymptote needs a
  lossless blocking index over term prefixes — a separate, larger change that
  this PR deliberately does not make.
- `tests/test_lexical_token_cache.py` — 13 tests: tokens and scores against an
  independent reference implementation with the cache cold and warm, mutation
  safety, the bound, the repeat lookup doing no regex work, and the write path
  recording the same supersession decisions, retirement flag included.

### Fix: recall logging is on by default, so `recall_log` is populated (#376)

- `LEVH_RECALL_LOG` now defaults to on. `recall_log` is the audit substrate
  Phase 2 of `docs/internal/SHARED-MEMORY-DESIGN.md` builds on ("who read this
  memory, and when"), and as an opt-in it held zero rows on a live store: the
  question Phase 2 asks had nothing to answer it from. The privacy cost stays
  bounded — the query is secret-redacted and truncated at 1000 characters, no
  memory content or scores are stored, and retention is capped by
  `LEVH_RECALL_LOG_DAYS` (30 days). An operator who considers typed queries too
  sensitive opts out with `LEVH_RECALL_LOG=0`; `/api/health` and
  `levh recall-report` report whether logging is on.
- `tests/test_recall_log.py` adds `test_a_recall_records_a_row_by_default`,
  `test_the_flag_turns_logging_off`, and
  `test_the_configured_retention_window_reaches_the_recall_path`, which proves
  `LEVH_RECALL_LOG_DAYS` prunes through the recall path rather than only in the
  docs.
- `tests/conftest.py`, `docs/testing.md` and the CI `hostile-env` job plant the
  opposite decoy now (`LEVH_RECALL_LOG=0`), so the behaviour-flag guard still
  fails on an unscrubbed variable instead of planting the new default.

### Feature: query-aware context window with a real token budget

- `get_context(query=...)` now compiles a topic-focused window: candidates are
  ranked by the same `H(x,ψ)` score `recall_memory` uses — vector/FTS candidates
  re-scored with the superseded penalty — and the token budget is filled in
  score order. A memory that is neither recent nor pinned can therefore reach the
  window when it is relevant, which the old recency/pin/importance ordering could
  never do. Without `query` the ordering is unchanged, byte for byte.
- `server/core/tokens.py` replaces the `len(text) // 4` rule of thumb with
  `estimate_tokens`, which weights word characters and punctuation separately.
  Code and identifiers tokenize markedly denser than prose, so the old rule was
  wrong in both directions; this one is still an approximation, but a far closer
  one, and it keeps the storage and recall layers free of any tokenizer
  dependency.
- `get_context_packing()` returns a `ContextPacking` alongside the text: which
  memories the budget admitted, which it displaced, how many tokens were used,
  and which mode produced the window. Ranking quality is otherwise unobservable —
  the text alone cannot show what it crowded out.
- Pinned memories remain mandatory in both modes. The budget governs only the
  optional material, and the assembled text is no longer sliced to the
  *requested* budget's character equivalent — that slice could cut a pinned
  memory out of the text while still listing it as included, which is a bug this
  change fixes rather than preserves.
- `query` is exposed on the MCP `get_context` tool and on `GET /api/v1/context`.
  The frozen contract is regenerated in this commit: `openapi.json` gains only the
  new parameter, and `sdk/typescript/src/generated/endpoints.ts` follows it.
- The ranked path adds no `except Exception` boundary. With a non-semantic (hash)
  embedder it skips the embed/vector work entirely and ranks lexically — the same
  split `recall` already makes, because that cosine is positional rather than
  semantic — so no failure needs swallowing. A real embedder that fails is left
  to surface, which keeps `docs/error-handling.md`'s 61-site boundary count
  accurate.
- `tests/test_context_window.py` — 22 tests: token-estimate properties
  (whitespace-only is zero, code is denser than prose, determinism, the per-memory
  cap), the layered path's unchanged behaviour and session isolation, and the
  ranked path's payoff (a relevant old memory that the layered window misses),
  budget enforcement via `used_tokens`, the included/omitted split, pinned
  survival on a one-token budget, project/session isolation, a blank query
  falling back to layered, and an empty store not raising.
- Four issues found in review of this change, all fixed here:
  - The layered path reported only *pinned* ids in `included` while short-term and
    episodic memories were also in the text, so the packing metadata misdescribed
    the window. It now records admission order for every memory admitted.
  - The ranked candidate pool was only the 50 most recent short-term memories plus
    episodic rows at `min_importance >= 0.5`, so an older or lower-importance
    memory could never be admitted however well it matched — which is the case
    the feature exists to fix. The pool now also takes a lexical scan over the
    in-memory store and the FTS candidates (widened with synonyms), matching
    `recall`'s sources.
  - The ranked predicate omitted the current-row check `recall` applies through
    `_valid_at`, so a retired (superseded) row could enter the window from the
    short-term deque or the vector store. It is now rejected.
  - The per-memory cap charged `MAX_MEMORY_TOKENS` while appending the *whole*
    content, so a memory of ~10,000 tokens was charged 2,000 and contributed all
    of its 45,000 characters: the cap hid the real cost instead of bounding it,
    and `used_tokens` under-reported. The admitted text is now truncated to the
    size the cap represents, in token space (`tokens.truncate_to_tokens`), and the
    assembled string is no longer sliced afterwards.
- `docs/api-reference.md`, `docs/mcp-tools.md` and `docs/mcp-client-config.md`
  describe the parameter.

### Feature: git connector — local repository history as memories

- New `git` connector (`server/connectors/git.py`) reads a local repository's own
  history and turns each commit into one episodic memory led by
  `<short-sha>: <subject>`, with the body, author, email and date in metadata. It
  answers *"who changed this, when, and why?"* from the repository rather than
  from a chat transcript. Distinct from the existing `github` connector, which
  pulls a remote repository's README, issues and PRs over the API: this one reads
  commit history from disk and never touches the network.
- Read-only by construction — `fetch` only ever runs `git log`, so an import
  cannot mutate a worktree, branch or index. No new dependency; it shells out to
  the `git` binary that is already required to have the repository.
- `repo_path` is required and must be the repository **root**. A subdirectory is
  refused with the correct root named in the error: git walks upward from any
  directory, so accepting a nested path would let a directory that merely sits
  beneath some unrelated repository (a temp directory under a home directory that
  is itself a repo, on this very machine) import that repository's entire
  history. `ref`, `max_commits`, `since`/`since_days`, `author`, `include_body`,
  `body_chars` and `timeout_seconds` are configurable; a ref that git would read
  as an option is rejected in `connect()`.
- Registered in the connector registry, so the existing REST routes, MCP tools
  (`import_from_app`, `list_connectors`, `get_connector_help`) and CLI `sync`
  pick it up with no route or tool changes — `openapi.json` is therefore
  unchanged, which `tests/test_openapi_contract.py` confirms.
- `tests/test_git_connector.py` — 21 tests: log parsing (including bodies with
  newlines and malformed records), one memory per commit, newest-first ordering,
  `max_commits`, `include_body`, `body_chars`, `author` filtering, the
  root-only rule and its "sibling directory must not import the outer repo"
  regression case, option-like ref rejection, a bad ref degrading to an empty
  list rather than raising, an empty repository, and an end-to-end import
  through `/api/connectors/import`.
- `docs/connectors.md`, `README.md` and `docs/ARCHITECTURE.md` list the new
  connector.
- No issue number on this heading: the connector was not previously tracked, and
  the maintainer explicitly waived the issue requirement for it rather than
  delaying the change behind an issue describing work already done. The commit
  message records the same.

### Refactor: convert the error boundary, token gate, result card and timeline to the i18n catalogue (#308)

- Four user-visible surfaces join the catalogue as follow-on conversions of
  #308: `src/app/error.tsx` (3 → 0), `src/components/auth-gate.tsx` (5 → 0),
  `src/components/memory-result-card.tsx` (4 → 0) and `src/app/timeline/page.tsx`
  (7 → 3). Each lowers its own ratchet entry in
  `frontend/scripts/ui-string-baseline.json`; the gate now stands at 38 files
  and 693 literals, down from 41 and 709.
- The timeline count is composed through `app.timeline.count.one` /
  `app.timeline.count.other` with a `{count}` placeholder rather than two
  literals, matching the interpolation-only message format the mechanism chose.
- The 3 residual hits on the timeline page are deliberate: `en-GB` and `2-digit`
  are `Intl.DateTimeFormat` option values and `connector:` is a source-id prefix
  stripped from `item.source` before display, not copy. A comment records why so
  a later pass does not "convert" them.

### Docs: record the commercial-surfaces decision rule (#298)

- Design issue #298 left the boundary between the four candidate commercial
  surfaces open. It is now settled by one test — does the surface need a second
  principal? — and recorded in `docs/internal/COMMERCIAL-SURFACES-DESIGN.md` so
  the decision is a fact in the tree rather than an issue thread.
- Adopt support/SLA/signed build now (no engine change); approve single-user
  hosted sync in principle as zero-knowledge and published-but-not-operated;
  route the team workspace and SSO/metering to the phase 2–4 triggers in
  `SHARED-MEMORY-DESIGN.md` now that #302's phase 1 landed. No runtime code
  changes.

### Feature: tenancy boundary as the degenerate single-user case (#302)

- The shared/team memory design landed in #362 with four open questions; they
  are now decided (one deployment with many workspaces, `project` stays a label
  inside a workspace, an agent principal belongs to the workspace, and phase 1
  is worth doing now) and phase 1 is implemented against them. Nothing
  user-visible changes: a single-user install is the degenerate case of one
  implicit workspace (`default`) and one implicit principal (`local`).
- `server/core/tenancy.py` carries the principal and workspace in a
  `ContextVar`, the same mechanism `request_context` already uses, so the
  storage layer resolves its boundary without every signature growing a
  parameter. `request_id_middleware` (in `server/middleware.py`) binds the
  local principal per request — the seam a later account layer plugs into.
- `memories` gains `workspace_id` (schema v4, additive, indexed) and every
  read/write in `server/core/db/` is scoped to it. A v3 store is migrated and
  every existing row is backfilled into `default`; nothing is dropped. The
  store stamps the boundary on write and ignores a caller-supplied
  `workspace_id`, so a request cannot choose its own workspace.
- The in-process vector store and short-term deque still mirror the whole
  store, and recall filters candidates by workspace — a partial mirror would
  silently make a row unrecallable. The store-wide maintenance passes (re-embed,
  demo purge) bind each row's own workspace around their write, since the scan
  spans workspaces while the write is scoped. `tests/test_workspace_tenancy.py`
  pins the single-user round trip unchanged and the cross-workspace
  invisibility of reads, counts, updates, deletes, recall and supersession
  cleanup.

### Fix: keep the committed LoCoMo artifact version in sync with releases (#361)

- `tests/fixtures/external_benchmark/locomo10_retrieval_hash.json` records the
  package version it was produced by, but `scripts/release.py` did not treat it
  as a version site and no test compared it. Once `pyproject.toml` was bumped,
  the artifact's `levh_version` silently went stale while
  `docs/memory-evaluation.md` still promised a byte-identical fresh run.
- The fixture is now a `VERSION_SITES` entry, so a release bump rewrites it;
  `assert_consistent` and
  `test_committed_artifact_is_well_formed_and_content_free` assert it matches
  the current package version, and a focused release-pipeline test reproduces
  the stale-artifact failure.

### Feature: frontend i18n extraction mechanism + drift gate (#308)

- The design issue asked for the extraction mechanism before any page was
  converted, because the choice decides how much of the ~20 pages has to be
  touched twice. It is now settled: a flat, key-addressed catalogue
  (`frontend/src/lib/i18n/en.json`) behind a `useT()` hook, with no runtime
  library and no ICU message format. Locale is a client value stored in
  `localStorage`, **not** a route segment, so the static export under
  `server/dashboard` is unchanged and does not multiply per locale. The
  decision and its trade-offs are recorded in
  `docs/internal/I18N-DESIGN.md`.
- A proof conversion lands the mechanism on one page (`settings`), one section
  (`access-token`) and one shared primitive (`ui/dialog`, whose close-button
  `aria-label` and screen-reader text were hardcoded). Its strings moved into
  the catalogue; nothing else was converted.
- `frontend/scripts/check-ui-strings.mjs` is the drift gate the issue called
  for: an AST scan that fails when a user-visible literal appears outside the
  catalogue. Because the tree is not converted yet, the gate is a *ratchet* —
  per-file counts in `frontend/scripts/ui-string-baseline.json` may only go
  down, so a new hardcoded string fails CI and a conversion must tighten its own
  entry. It runs in `npm test`, which the `frontend` CI job already runs.
- Only `en` ships. No second locale is promised; the mechanism makes adding one
  a data change rather than a refactor.

### Refactor: convert the app chrome to the i18n catalogue (#308)

- The chrome every page renders is now catalogue-driven: `theme-switcher`
  (6 → 0, labels composed with `{theme}` interpolation), `sidebar` (27 → 2) and
  `header` (30 → 3). The nav model carries `labelKey` instead of English copy.
- The residual hits are deliberate, not missed: the sidebar's `LEVH` brand and
  version badge are matched by `scripts/release.py` and must stay literal, and
  the header's `INPUT`/`TEXTAREA`/`SELECT` are DOM tag names compared against
  `event.target.tagName`, not copy.
- `src/app/layout.tsx` is left unconverted: its strings live in the Next.js
  `Metadata` export, evaluated at build time outside any client component, so it
  needs its own mechanism rather than the `useT()` hook.
- The drift gate now skips a literal that is exactly a catalogue key, so keys
  held in a data model are not counted as copy; the exception is non-heuristic
  (the string must exist in `en.json`) and is pinned by a detector test.

### Feature: retrieval-only external benchmark (LoCoMo) for the self-authored harness (#340)

- `levh benchmark-locomo` measures LEVH against the public LoCoMo benchmark
  using retrieval-side metrics only — no LLM judge, so it stays offline and
  deterministic. The self-authored golden-fixture evaluator can only tell you
  whether a change regressed *our* scenarios; this is the external yardstick
  the issue asked for.
- `server/core/external_benchmark.py` feeds each conversation through the real
  admission gate and `recall`, one memory per turn, and scores recall@k / MRR
  against the turns LoCoMo labels as evidence. The dataset is not vendored and
  never downloaded — `--data` points at a checkout.
- The adversarial category is reported as an **evidence-retrieval proxy**, not
  an abstention rate: LoCoMo does not label an adversarial question as absent
  from the conversation and boolean recall cannot decline. Answer abstention
  needs an LLM judge and is deliberately out of scope.
- Turns are pinned so wall-clock decay cannot flip near-ties, which makes a
  hash-embedder run byte-identical; the committed artifact
  `tests/fixtures/external_benchmark/locomo10_retrieval_hash.json` is
  reproducible. It records a lexical floor (hit@1 0.3581, MRR 0.4486 over 1536
  questions), not a semantic result.

### Fix: ed25519 envelope verification from a private key file (#338)

- `server/core/federation.py::_load_ed25519_public` now calls
  `private_key.public_key()` to derive the public half from a private PEM.
  Returning the bound method itself made `verify_envelope` raise
  `AttributeError` when the receiver held the sender's own key file — the
  documented single-file case — instead of verifying the envelope.

### Feature: signed federation envelope — provenance-verified export/import (#338)

- New `server/core/federation.py` signs a `full_export` bundle into a
  self-describing envelope (node id + algorithm + signature) with
  `hmac-sha256` (shared secret) or `ed25519` (operator-held PEM key). Any
  tampering invalidates the signature and `verify_envelope` rejects the whole
  envelope rather than importing part of it.
- New CLI pair `levh federation-export` / `levh federation-import`. Import
  verifies the signature first and only then feeds the bundle's memories
  through `import_memories_gated`, so the admission gate stays the boundary
  for untrusted peer input. Offline only — no transport in this slice.

### Fix: drop the test-only `_count_quarantined_rows` wrapper (#354)

- `server/commands/doctor.py` no longer carries `_count_quarantined_rows`: it
  was never called in production, which counts quarantined rows through
  `_quarantined_rowids` directly. The test that used it now calls the same
  function production does, so the two cannot drift.

### Fix: the env template gate reads `get_env`, and the template lists what it finds (#351)

- `tests/test_docs_match_code.py::_referenced_env_names` now also resolves
  `get_env(...)` call sites — a literal or a module-level string constant —
  and normalizes each through `accepted_env_var_names`, so a variable read
  only under its bare spelling still reaches the comparison. The gate was
  green while `.env.example` omitted `LEVH_SQLITE_DB_PATH` and
  `LEVH_SYNONYMS_PATH` because it only looked for `LEVH_*` literals.
- `.env.example` gains `LEVH_SQLITE_DB_PATH` (canonical alias of the bare
  `SQLITE_DB_PATH` it already listed) and `LEVH_SYNONYMS_PATH`, which
  `docs/configuration.md` and `docs/ARCHITECTURE.md` document but the template
  never surfaced.

### Fix: mypy ratchet gap — `procedure.py` and `guard.py` (#350)

- `MemoryEngine` now declares `db: Database` and `episodic: EpisodicMemory` at
  class level. Both are assigned in `wire_engine`, but the mixins that hold
  them are hidden from mypy by `follow_imports = "silent"`, so a module typed
  against `MemoryEngine` could not see `engine.db` or `engine.episodic`.
  Naming the two storage collaborators at the class level lets the type
  checker resolve them without changing how the engine is wired.
- `server/core/procedure.py` and `server/core/guard.py` join the
  `[tool.mypy].files` ratchet, so the three previously-invisible
  `attr-defined` errors now fail CI if they return. The ratchet only grows.
### Feature: bi-temporal validity — retire superseded facts, keep them auditable (#335)

- A memory now carries a **world-time validity interval** alongside its
  system-time timestamps. `valid_from` opens at write; `valid_to` closes when
  a newer memory supersedes it. A retired fact is no longer *current*, so it
  drops out of ordinary reads — but the row is never deleted, stays auditable,
  and is reachable through a point-in-time read.
- `POST /api/memories/recall` and the `recall_memory` MCP tool take `as_of`
  (an ISO-8601 instant) to ask "what did the store believe then", and
  `include_superseded` to audit what a current fact replaced. `GET
  /api/memories` shares the same filter, so a retired fact cannot leak back in
  through the list surface. An `as_of` read is always read-only: a question
  about the past must not reinforce a belief the store holds now.
- **Retirement is opt-in** (`LEVH_SUPERSESSION`, default off). This is the
  point the issue is emphatic about: forgetting and supersession are different
  problems. The write path already weakens a whole same-project neighbourhood
  (wide interference), and turning every such hit into a retirement would hide
  rows a user never superseded — it broke dedupe/consolidation in the first
  cut of this change. So weakening stays as it was, and only the flag turns a
  near-identical write into a retirement.
- Known limit, recorded in `_retirement_enabled`: the candidate key is
  near-identical content, which cannot distinguish a genuine one-value edit
  ("...is main" → "...is prod", lexical overlap 0.75) from a templated
  enumeration ("...number 3" → "...number 4", overlap 1.00). With the flag on,
  a templated pair retires like a supersession. Acceptable for a prototype an
  operator turns on deliberately; not acceptable as a silent default, which is
  what the flag encodes.
- Schema v3 adds `valid_from`/`valid_to`/`superseded_by` (additive, nullable)
  and backfills `valid_from` from `created_at` on connect. The legacy
  `metadata.superseded_by` pointer is deliberately **not** backfilled into
  `valid_to`: that pointer is the wide interference signal, not a retirement,
  so old rows start current. Deleting a replacement reopens its predecessor's
  window, mirroring the existing metadata-pointer cleanup.

### Fix: a global guard rule reaches a project-scoped check (#337)

- `list_rules` passed `project` straight through to `search_memories`, which
  filters `memories.project = ?` exactly — so a rule recorded *without* a
  project was invisible to a project-scoped `check_action`, and the gate could
  return `allow` for the one mistake that applies everywhere. A global rule is
  the most general kind, not the least.
- The merge is done **in the query**, not on the results. `search_memories` now
  takes `include_global` and widens `project = ?` to
  `(project = ? OR project IS NULL)` inside the same `WHERE`; `episodic.search`
  forwards it; `list_rules` sets it. Filtering a fetched page in Python would
  have been wrong: the query applies a `LIMIT`, so a page of pinned memories
  from other projects — none of which carry `RULE_TAG` — would have filled it
  and the applicable global rule would never have reached `check_action`.
- The flag defaults to `False`, so exact project filtering is untouched for
  every other memory search; the guard is the one caller that opts in.
  `include_global=False` still gives a strict single-project view.

### Feature: pre-action judgment gate — check a proposed action against recorded rules (#337)

- `guard.py` recorded a corrected mistake as a pinned rule plus a violation row,
  and its docstring drew an explicit line: deciding whether a *proposed* action
  violates a rule is a different problem, needing a latency budget and a
  false-positive story. `check_action` is the first thing to cross that line,
  on the terms the docstring set.
- The matcher is **deterministic and model-free** — the same lexical,
  stem-aware overlap `lexical.py` and `conflict.py` already use. No network, no
  LLM, nothing on the hot path that can fail closed. It lives in
  `server/core/action_gate.py` as a pure function, so the decision is testable
  without a database.
- The verdict is **advisory**: `warn` or `allow`, never `block`. A warning says
  "this overlaps something you got wrong before"; whether that is an
  instruction stays the caller's policy, so the gate does not become a
  permission system.
- Matching is narrow on purpose. A rule's `wrong_action` and its `task` are
  scored **separately** and the stronger wins, so a terse sharp rule is not
  diluted by a verbose task; a match needs at least two shared content words
  and 60% coverage of one description. An unrelated action is silent, which is
  the property that keeps the one warning that matters from being dismissed
  with the rest.
- Read-only: it touches no counter, decay clock or violation row, so asking a
  question cannot change the answer it reads.
- Surfaces: `POST /api/guard/check`, the `check_action` MCP tool (in the
  `work` profile — a gate consulted only in admin sessions is consulted too
  late), and `GuardService.check_action`.
### Feature: procedural memory — propose repeatedly-reused memories as skills (#339)

- `MemoryType` has two values, `short_term` and `episodic`; the taxonomy's third
  and fourth, semantic and procedural, were missing. This lands procedural, and
  it lands it the way the research the issue cites does: **a skill is not stored
  the first time it is seen — it is verified by repeated successful reuse before
  it is promoted.**
- The raw material was already in the store and unread. `memories.recall_count`
  and `memories.frequency` count reuse and nothing consumed them as a signal;
  `violations` records a rule that failed. `server/core/procedure.py` reads
  those three counters and nothing else — no model, no network, no new schema —
  which is what makes the rule a pure function and the whole path offline.
- **A tag, not an enum value.** Promotion marks a memory `levh-procedure`.
  Adding a `MemoryType` member would touch the model, the schema's CHECK
  constraint, the docs gate and the MCP surface for a distinction the store does
  not need to enforce — and `RULE_TAG` is the precedent for exactly this.
- **Proposed, never promoted.** Nothing pins a memory, clears its decay clock or
  changes its type. A candidate becomes a row in the findings inbox — the same
  "signal, not verdict" surface `conflict.py` and the admission gate's `review`
  verdict use — and a person promotes it. The *proposal* is a function of the
  counters; the *promotion* is a decision this layer never makes.
- Three exclusions, each with a reason: a **pinned** memory is already exempt
  from decay; an **already-tagged** memory is a decision a human made; a memory
  with a **recorded violation** is not a success story. The last is the only
  clause that can fail a memory the counters alone would pass — it is the
  "no violation recorded against it" requirement, and it is also the whole
  demotion story: a procedure that later fails is caught by the same rule.
- The thresholds are all three together (`recall_count >= 3`,
  `frequency >= 3`, `importance >= 0.5`), not any: a memory recalled three times
  in one session is a hot query, not a skill.
- Ships with the **"skill promotion"** golden fixture the issue asked for: a
  memory reused three times with no violation becomes a proposed procedure; one
  reused once does not; one with a violation does not. The evaluation report
  gains a `procedures` surface counting *proposals*, never promotions.
- The rule is deliberately not on the librarian loop yet. The proposal path is
  the deliverable; putting it on a timer is a follow-up, though the finding
  fingerprint already folds a repeated proposal into one row (it bumps
  `occurrences` rather than filing a duplicate), so a loop would not spam the
  inbox.

### Feature: recall quality from the store's own recall log (#336)

- `recall_log` has recorded every recall's ranked result ids since it landed,
  with a docstring saying the number it exists to produce is *"of the memories
  I was handed, how many were worth having"* — and nothing computed it. The new
  `levh recall-report` does, offline and deterministically.
- The score is an **existence-and-retention proxy**, not precision against
  labelled relevance, and it is not a bound in either direction: a returned
  memory counts as a hit when it still resolves in `memories` and its question
  has not since stopped returning it, so an irrelevant-but-live result scores
  as a hit, and a memory re-ranked away counts as churn. The report says all of
  this in its own `limits` field rather than implying a labelled score; read the
  trend across runs on one store, not the absolute number.
- Churn is keyed on query text, project and top_k, so the same question under a
  different project or window cannot contaminate it. `session_id` is
  deliberately excluded — the store is shared across sessions, and
  "this question stopped returning this memory" is a store-level fact.
  `min_importance` is not stored in `recall_log`, so it is a noted deferral.
- `server/core/recall_quality.py` is pure (`build_recall_report` takes rows and
  an id set, no DB and no clock), so the report is byte-identical across runs;
  the window is the log's own oldest/newest row, never the time it ran.
- `--json` prints the full report; `--output` also writes it to disk, with its
  status line on stderr so stdout stays valid JSON for a pipe. An empty log
  prints "no recalls logged", not a precision of 0.0 — nothing was asked is not
  everything failed.

### Feature: response schemas for the full REST surface (#307, #309)

- The published contract declared request bodies precisely but left every `200`
  response an empty object, so SDK clients could only receive `unknown`. The
  full REST surface now declares what it returns — 108 of 110 operations
  across sessions, entities, findings, agents/checkpoints, attachments,
  conflicts, connectors, knowledge (people/organizations/timeline/briefing/
  meeting-prep), guard, memory extras (dedupe, held memories, secrets,
  trust, import/export), system, librarian and onboarding. The two untyped
  operations have no JSON body (binary backup/metrics exports). Each shape
  was verified against the live handler response field-by-field rather than
  guessed.
- `scripts/export_openapi.py` is the regeneration counterpart of the contract
  freeze test, so a deliberate schema change can be committed with its
  contract update in one step.
- The TypeScript SDK regenerates with ~120 new response types; untyped
  operations keep the honest `unknown` default.

### Fix: make the SAST nosec staleness test pass on Windows (#103)

- `test_sast_nosec_annotations_all_still_suppress_a_live_finding` compared
  bandit's `filename` field against the annotation scan's posix-normalised
  paths verbatim; on Windows bandit reports `server\\commands\\doctor.py`, so
  every real finding mismatched and all nosec annotations were falsely
  reported stale. The comparison now normalises both sides through
  `Path.as_posix()`.

### Fix: bound the write-storm rebuild-count assertion to the hot loop it
exists to catch (#103)

- `test_write_storm_does_not_retry_per_write` asserted `attempts <= 10`, but
  the debounce admits ~10 retries per second by design and a loaded runner
  measured 13 in its storm window — a timing flake, not a hot loop. The
  hot loop the test exists to catch is one attempt per write (50); the
  bound now asserts that: `attempts < 50` and `warnings < 50`.

### Fix: a row stored without an id can be repaired, not only reported (#324)

- `levh doctor` counted quarantined rows and stopped there. The rows that most
  need naming are the ones with no `id` to name them by, and every deletion path
  takes an id, so the warning described a loss with no way out.
- It now names the quarantined rows by rowid, and `levh doctor --fix-ids` gives a
  row whose only defect is a missing id a generated one. The memory comes back to
  recall and becomes reachable by `levh purge`; the stale FTS entry keyed on the
  NULL is dropped in the same write. A row rejected for any other reason keeps its
  content and its type untouched — a missing id is the one defect this repairs.
- Doctor still writes nothing without the flag, and the repair waits at most 5 s
  for a store a live server is writing to rather than hanging the command an
  operator runs to find out what is wrong.
- Two new `except Exception` boundaries (a failed repair, an optional hint), so
  the count in `docs/error-handling.md` moved 59 to 61.

### Perf: recall searches a matrix, not a restacked copy per call (#78)

- `VectorStore.search` rebuilt `np.stack([...])` over every candidate on every
  call — an O(n) copy per query, on top of a per-query norms pass and a full
  `argsort`. At 20K 384-d vectors an unfiltered top-k search cost ~31 ms and a
  filtered one ~35 ms.
- Each dimension now keeps a normalised, capacity-doubling row matrix plus an
  `id -> row` map, so a search is one `matrix @ query` product; ranking above
  the cut uses `argpartition` (O(n)) and only the survivors are sorted. The
  same 20K search now costs ~0.8 ms (about 40x) and a filtered search ~9 ms
  (about 4x); the predicate still runs per row, unchanged.
- Behaviour is preserved: the same cosine scores, the same
  predicate-before-ranking contract, and mixed-dimension tolerance via
  per-dimension buckets. Removal is O(1) (tail swap) and re-adding an id
  replaces its row in place.

### Feature: an empty recall says why it was empty (#78)

- An empty result has several indistinguishable causes — no memories at all, a
  filter that excludes every match, or a query whose wording appears nowhere —
  and they call for different fixes. `RecallResult` now carries a
  `RecallDiagnosis` when nothing was returned: `stored_total`,
  `in_scope_total`, a per-filter exclusion count, the query terms actually
  matched on, and plain-language `reasons`.
- The counts come from the same table the candidate pipeline reads, so the
  reason is a fact about the store rather than a guess about which stage
  dropped the row. A wording mismatch is reported ahead of a filter, because a
  filter is not what emptied a recall that could match nothing anywhere.
- Exposed on `POST /api/memories/recall` as `diagnosis` (null when the recall
  returned something) and as a one-line "Why:" in the `recall_memory` MCP tool.
- Model-free and deterministic: no embedder is consulted for the diagnosis.

### Fix: a differently scoped fact no longer demotes the real one (#78)

- Model-free supersession scored overlap one-way, the same shape as recall's
  query coverage. That let a memory which merely *contains* another's words
  count as a replacement: "the production deploy branch is prod, not main" was
  marked superseded by "the staging deploy branch is stage, not prod", because
  the near-miss answers every word of the real fact while the real fact does
  not answer every word of the near-miss. The real answer was then demoted and
  dropped out of the top hit.
- Supersession now scores symmetric coverage (`lexical.mutual_similarity`, the
  minimum of both directions) and the floor sits above the topic-frame overlap
  (~0.6) that a differently scoped fact produces, so only a genuine
  restatement or one-value edit is treated as a replacement.
- Recall's ranking coverage is unchanged; only the write-path supersession
  test moved.
- On the hardened benchmark corpus this restores `hit@1` from 0.667 to 0.714
  and `mrr` from 0.778 to 0.802, so the floors move with it and the gate holds
  the real fact at the top.

### Feature: a superseded fact ranks below the one that replaced it (#78)

- Writing a near-identical memory weakens the older one (retroactive
  interference), but weakening only lowers the score the old memory *will*
  have: it decays faster from then on, while today's ranking is untouched. The
  replaced fact still tied with its replacement and could outrank it on
  importance or access frequency — "forgetting works, but the old answer keeps
  coming back first."
- The write path now records the supersession on the older memory
  (`metadata.superseded_by` / `superseded_at`), and recall adds a small,
  bounded penalty so the current fact wins. The penalty is smaller than the
  gaps the four weighted terms produce, so it breaks a tie or a small lead
  without letting a stale fact beat a genuinely better match.
- The demotion is shown in the `explain` breakdown as `superseded_penalty`, and
  the single-memory score route applies the same term, so the two surfaces
  agree on the score a memory ranks with.
- Deleting the replacement clears the pointer in SQLite and in the in-memory
  copies recall actually scores, so a removed replacement cannot leave its
  predecessor demoted.

### Feature: the recall-quality gate watches a corpus that can actually fail (#78)

- The gate was real but toothless: the corpus was easy enough that every metric
  sat at 1.0, so no ranking regression could ever move a number below its
  floor. The floors were the corpus's own perfect score, not a quality bar.
- The corpus now mixes exact-match queries with paraphrases that share no
  content word with the stored memory — reached only through the synonym layer
  or the language-agnostic stem — and adds near-miss distractors that carry a
  query's vocabulary but answer a different question (a staging branch beside
  the production one, an admin-panel password beside the API's JWT).
- The floors are the real numbers the pipeline now achieves (`hit@1` 0.667,
  `hit@3` 0.905, `hit@5` 0.905, `mrr` 0.778 on 21 queries), below 1.0, so a
  weight tweak or a candidate-source change that reorders results fails the
  build instead of passing unnoticed.

### Feature: recall learns the words you might use instead (#78)

- Model-free ranking matches the words of the query against the words of a
  memory, which finds an inflection (`migrasyon` → `migrasyonu`) but not a
  synonym: a memory about JWT authentication shared no surface word with "how
  do users log in" and so could never become a candidate, however well it
  answered the question. A query term is now expanded with the terms the store
  considers equivalent, and the expansions take part in candidate retrieval
  and in the lexical score.
- Sources merge: a small built-in map for equivalences that cost nothing to
  know, and a vocabulary file. `LEVH_SYNONYMS_PATH` points at a store's own
  file; unset means the vocabulary shipped with the package
  (`server/data/synonyms.json`), so expansion works out of the box. The file
  is cached by mtime, so editing it takes effect without a restart.
- Multi-word members match as phrases, so "log in" reaches its group even
  though the tokenizer also sees "log" and "in".
- The table is deliberately not applied to the duplicate check: two memories
  that merely use different words for the same idea are not duplicates, and
  widening that comparison would start dropping real memories.
- Recall also bridges to the entity graph: a query term that names an entity
  pulls the memories linked to it, labelled `entity` in the `explain`
  breakdown. The graph already stored this; it was only ever exposed as its
  own endpoint, so recall could not use it as a candidate source.

### Feature: the recall-quality benchmark is a CI gate, not just a report (#78)

- `levh benchmark --check` exits non-zero when a gated metric is below its
  floor, and CI runs it on Python 3.12. Every unit test can pass while
  ranking quality quietly drops — a weight tweak or a candidate-source change
  moves hit@k without breaking an assertion — so this is the only thing
  watching the numbers.
- Only the model-free (`hash`) mode is gated. It is deterministic, so the same
  corpus yields the same numbers on every runner; a semantic mode's numbers
  depend on the installed model and are not gated. Floors live in
  `server/core/benchmark.py::QUALITY_FLOORS`.

### Feature: hybrid retrieval — full-text candidates join the vector store (#78)

- The vector store is process-local and only ever holds rows that had an
  embedding. A row without one — imported by a peer, or left vector-less by a
  mode switch — was invisible to every candidate path, so recall could never
  return it however well its words matched. Recall now also asks SQLite's FTS5
  index, which is keyed on content and reaches those rows regardless of
  vectors; the database is the source of truth and it was sitting unused as a
  recall candidate source.
- FTS candidates are ranked by bm25, then re-ranked by H(x,ψ) like every other
  candidate, and are labelled `keyword` in the `explain` breakdown.
- In semantic mode a candidate reached only by FTS has no vector the query can
  compare against, so it is scored on term coverage and reported as such
  rather than as a measured-looking cosine of 0.
- Query filters (project/session/importance) gate the FTS source too, and a
  runtime whose SQLite lacks FTS5 simply contributes no FTS candidates —
  recall degrades to the previous vector-only behaviour.

### Feature: recall can explain why a memory ranked where it did (#78)

- A recall score is a weighted sum of four penalties, so the number alone
  cannot separate a memory that *matched poorly* from one that *matched well
  but decayed*. Those call for opposite responses — rephrase the query vs.
  re-read and reinforce the memory — and "it forgot" versus "it never matched"
  is exactly the ambiguity behind the recall complaints.
- `recall(explain=True)` (REST `explain`, MCP `recall_memory(explain=true)`)
  returns, per result: which signal drove the ranking (lexical in model-free
  mode, cosine with a real embedder), the raw cosine even when it did not rank,
  where the candidate came from (`vector` or `keyword` — a stale vector the
  query dimension skipped is found by terms and labelled), and the four
  components that sum to the score.
- Off by default, and the ranking is identical either way; the components are
  already computed on this path, so there is no extra work — only a larger
  payload when asked for.

### Feature: `levh reembed` repairs vectors left in a previous embedder's space (#78)

- Switching `EMBEDDER_MODE` (`hash` → `local`/`openai`/`ollama`, or back) leaves
  every stored vector in the *old* embedder's space. Recall compares only
  vectors whose dimension matches the query and silently skips the rest, so the
  pre-existing memories stop being reachable — the same "it never remembers"
  symptom from a second cause. `levh doctor` warned about this but offered no
  way out.
- `levh reembed` re-derives each vector from its content, the only input the
  embedder ever saw, and needs no source beyond the store. `--dry-run` reports
  the stale set (with a per-project breakdown) without touching anything;
  `--project` narrows the run.
- Staleness is judged by `metadata.embedding_provenance`, written on every
  store/update: a memory is stale when its recorded provider/model/dimension
  differs from the active embedder. Re-running is a no-op once the store
  matches.
- The engine mixin (`server/core/engine/reembed.py`) updates the live vector
  store in the same step as the DB row, so a running server does not keep
  serving the old vector until its next reload.
- `levh doctor`'s dimension warning now names the command.

### Fix: model-free recall is language-agnostic, so inflected queries match (#78)

- Symptom: model-free recall (the previous entry) ranked on exact word
  overlap, which assumes every term is stored and queried in the same surface
  form. Turkish, a first-class store language, inflects: a memory stored as
  "Veritabanı migrasyonu ... çalışır" was missed by "migrasyonlar ne zaman
  çalışıyor", and "deploy" was missed by "deployu".
- Fix: `server.core.lexical` now treats two words as the same term when they
  share a long enough opening — a language-agnostic stand-in for stemming, with
  no stemmer, dictionary or per-language table. `migrasyonu`/`migrasyonlar`,
  `deploy`/`deploying` match; `config`/`confirm` share three characters, below
  the four-character floor, and do not. The Turkish function words ("bir", "ve",
  "ile", "bu", …) join the stopword list so they cannot manufacture overlap.
- The trade is deliberate: short stems over-cover on purpose, because recall
  scores query coverage, where a false positive costs a little precision while a
  false negative hides a memory the user asked for.
- `server/core/benchmark.py` grows three Turkish rows plus two Turkish
  distractors and a Turkish end-to-end recall case in
  `tests/test_lexical_recall.py`; hit@1 stays 1.0 across both languages.

### Fix: model-free recall answers, and the hash gate stops losing new memories (#78)

- Symptom: with no embedding model installed (the default `auto` mode when
  `sentence-transformers` is absent, i.e. every plain `pip install levh`), a
  memory could be written without error and then not come back from recall.
  `forget` worked; remembering did not.
- Cause, two halves:
  1. The `hash` fallback embedder is positional-char based, so its cosine
     measures character positions, not meaning. A memory whose every content
     word matches the query could rank below noise that merely shares a prefix,
     so recall returned the wrong entries.
  2. That same cosine fed the admission gate. Unrelated sentences score ~0.83
     and distinct facts sharing a prefix cross the 0.90 "possible duplicate"
     threshold, so genuinely new content was answered `review`, parked in
     `held_memories`, and never admitted — invisible to recall.
- Fix: `Embedder.is_semantic` states whether the resolved mode yields
  meaning-bearing vectors (only `hash` is `False`), and every decision that
  treated cosine as meaning branches on it:
  * recall ranks model-free mode on query word-overlap
    (`server.core.lexical`) and pulls keyword candidates the positional cosine
    missed;
  * the admission gate narrows to *exact* duplicates under `hash` (a
    byte-for-byte re-store still rejects) instead of the near-duplicate band;
  * retroactive interference uses a lexical floor instead of the cosine
    threshold, so a superseding edit still weakens the older memory while an
    unrelated one does not.
  Under a real embedder (`local`/`ollama`/`openai`) the cosine is used exactly
  as before. No vector is rewritten and no migration is needed — the same
  `hash` vectors are stored, they are just not trusted for ranking.
- Measured on `server/core/benchmark.py` under `EMBEDDER_MODE=hash`:
  hit@1 0.5 → 1.0, MRR 0.608 → 1.0.
- Covered by `tests/test_lexical_recall.py`: five distinct facts stored and
  recalled with no model, keyword rank beating positional noise, an exact
  duplicate still rejected, and supersession still weakening the older memory.

### Connectors: Jira and Linear, pull-on-demand

- Two connectors were registered but did not exist: the report's connector list
  named Jira and Linear, and `docs/connectors.md` promised them nowhere. Both now
  exist, follow the `github`/`notion` shape (httpx, no SDK), and are registered in
  `server/connectors/__init__.py`, so they appear in `list_connectors()`, the
  `/api/connectors` routes, and `import_from_app`.
- `jira` uses Jira Cloud REST API v3. The legacy `GET /rest/api/3/search` is
  deprecated in favour of `/rest/api/3/search/jql`, and the default JQL is
  `updated >= -90d` — a first sync must not walk an entire site by accident.
  Atlassian Document Format descriptions are flattened to text, because a nested
  ADF tree stored as-is is unsearchable.
- `linear` uses the GraphQL API with cursor pagination; `team_ids` and
  `project_ids` translate into Linear's `IssueFilter`.
- Both are capped at 100 issues by default and stop on a short page, so a single
  invocation is bounded. Sync is one fetch per call — LEVH has no scheduler, and
  the roadmap's "pull-on-demand or worker" question is answered by the framework
  that already exists: on-demand.
- Covered by `tests/test_jira_linear_connectors.py`, which drives the real
  connector code against `httpx.MockTransport` and asserts the outgoing request
  (auth header, JQL, filter, cursor) as well as the parsed memory.

### TypeScript SDK, generated from the committed contract

- The roadmap deferred a TypeScript SDK on one question: generate it from
  `openapi.json` or hand-write it. It is generated. The contract is already
  frozen by `tests/test_openapi_contract.py` and is the thing clients are told
  to code against, so a generator reading the contract cannot drift from the
  published API the way a hand-written client would.
- `scripts/generate_sdk.py` emits `sdk/typescript/src/generated/{types,endpoints}.ts`
  from `openapi.json` alone. `scripts/release.py` now bumps the SDK's
  `package.json` too, and `assert_consistent` checks it, so a release cannot
  leave it behind.
- What the contract supports is the interesting part: it declares request
  bodies but **no response schemas** — every 200 is an empty object across all
  102 operations. So the SDK's request types are exact and its responses are
  `unknown`. A generated `interface MemoryResponse` would compile and then
  silently stop matching the server; `unknown` is the honest answer, and
  `tests/test_typescript_sdk.py` fails the day response models appear, as the
  prompt to tighten it.
- The client has no dependencies and no build step: Node 22.6+ strips the type
  annotations itself, so `node --test` runs the shipped `.ts` files. A
  published package that a caller can audit in an afternoon.
- Covered by `tests/test_typescript_sdk.py` (drift, determinism, version,
  operation-table completeness) and `sdk/typescript/src/client.test.ts`
  (12 tests over URL building, headers, body serialisation and error mapping).

### Pages: retire the GitHub Pages deployment (#103)

- `deploy-pages.yml` published `docs/` to Pages, and the custom domain
  `levh.ai-ulu.com` was never claimed — the site answered 404 on the domain
  while `ali-ulu.github.io/levh/` worked, and `pyproject.toml` shipped both as
  the package Homepage and Documentation URL. The deployment is removed and the
  three places that pointed at it now point at the README: the PyPI project
  URLs, the README badge, and the landing page's `og:url`.
- `docs/index.html` is kept as the landing page source so it can be hosted
  elsewhere later; nothing in the repo serves it now.

### Dashboard: serve an export that carries its bundles (#103)

- A fresh checkout served a blank dashboard. `frontend/out` is committed as HTML
  shells while its content-hashed `_next` bundles are gitignored and kept out of
  the release commits, and `_dashboard_dir()` accepted the first directory with
  an `index.html` — so it chose that partial export, `/` answered 200, and every
  chunk 404'd while React never hydrated. The packaged copy under
  `server/dashboard` was complete and never reached. `_dashboard_dir()` now
  requires `_next/static` before it trusts an export and falls through to the
  packaged copy; an export with an `index.html` but no bundles is still returned
  as a last resort, so an intentionally bundle-less directory stays servable.
  Covered by `tests/test_dashboard_dir.py`.

### Docs: one tool count, and a test that keeps it that way (#103)

- The README's documentation table said "All 69 tools" while the feature list
  four sections above said 73, and the landing page at `docs/index.html` still
  advertised 59. Three answers to one question, none of them checked.
  `README.md` and `docs/index.html` now say 73, and
  `test_no_published_prose_quotes_a_stale_tool_count` reads every count in the
  root `*.md`, the published `docs/*.md` and the landing page against
  `server.tools.profiles.profile_counts()`, so the next tool cannot leave one
  behind. `CHANGELOG.md` is excluded: each entry records the count that release
  actually shipped, and forcing those to today's number would falsify history.

### Contributing: require DCO sign-off (#103)

- `CONTRIBUTING.md` now asks for `git commit -s`, and the pull request template
  carries it as a checklist item. The project is AGPL-3.0-or-later; a
  contribution with no provenance cannot later be relicensed or offered under a
  commercial term without going back to every author, and the sign-off is what
  keeps that door open. It is not a copyright assignment.

### Frontend: an automated accessibility gate (#103)

- Accessibility coverage was manual and thin — 18 `aria-label` attributes
  across 10 files and 18 pages, with no automated check. `jest-axe` is wired into
  the vitest setup and `src/components/ui.a11y.test.tsx` runs axe over the UI
  primitives every page is built from: labelled form controls, a titled dialog,
  and a card. One test asserts axe *rejects* an unlabelled input, so a broken
  matcher registration cannot masquerade as a clean suite.

### Frontend: six comboboxes had no accessible name (#103)

- The primitive-level gate above never rendered a page, so it could not see the
  filters built on top of the primitives. `src/app/pages.a11y.test.tsx` renders
  each top-level page and runs axe over the result, and it immediately found
  three `button-name` (critical) violations on `/memories`. The cause is
  structural, not cosmetic: Radix `SelectTrigger` renders `role="combobox"`, and
  ARIA takes an author-provided name for that role — its inner text is not one,
  so the trigger announces as "combobox" with no label. `aria-label` added to all
  six triggers (`memories`: memory type, project, source; `projects`: context
  file format; `onboarding-empty-state`: client, tool profile). Verified against
  the real browser a11y tree, not just the component harness: axe reports 0
  violations across the top-level routes and the three comboboxes now expose
  "Memory type", "Project filter", "Source filter".

### Frontend: end-to-end tests over a real server and browser (#103)

- Every existing frontend test mocks `@/lib/api` and every backend test imports
  the app directly, so nothing exercised a page against the JSON the server
  actually returns — the seam where a renamed field or a moved route survives
  both suites. `frontend/e2e/` boots `levh serve` on two ports (one tokenless,
  one gated by `LEVH_TOKEN`) against throwaway SQLite databases and drives it
  with Playwright: the dashboard serves and hydrates, every top-level route
  renders without a client-side crash, a memory written from the UI appears in
  the list and in search, a memory written over MCP SSE appears in the
  dashboard, and the auth gate locks page content until the token is entered and
  rejects a wrong token at the API. `workers: 1` because the servers share a
  SQLite file. A new `e2e` CI job runs them after building the export, and
  uploads the Playwright report when it fails.

### Frontend: the E2E server helper rebuilds an incomplete export (#103)

- `frontend/out/` is committed as HTML shells, but its `_next/` bundles are
  gitignored and excluded from the release commits, so a fresh checkout has an
  `index.html` that points at hashes no process can serve. The helper's "build
  only if `index.html` is missing" check therefore left that partial export in
  place, and the server answered `/` with 200 while every chunk 404'd. It now
  requires `out/_next` to exist before trusting the export. The underlying
  mismatch between what the release commits and what `_dashboard_dir()` prefers
  is tracked separately.

### Frontend: the search shortcut is real now (#103)

- The header printed "⌘ K — Search memories" and the Quick Help dialog listed
  it alongside ⌘⇧A, but no listener existed for either key: the badge was
  decoration and the shortcut did nothing. A documented shortcut that is dead
  reads as a broken app rather than an unbound key. `CommandPalette` now backs
  the badge — a dialog over the same recall endpoint, with debounced search,
  arrow-key navigation, Enter to open the memory and a live-region result
  count. ⌘K toggles and ⌘⇧A reaches quick capture, but only outside a text
  field, where that combination is select-all and stealing it would break
  editing. The header's inline `<form>` was removed rather than kept as a
  second, divergent search surface. Covered by `palette.spec.ts` (browser) and
  `command-palette.a11y.test.tsx` (named dialog, labelled field).

## 2.32.0

### Frontend toolchain: Tailwind v4, ESLint 9, Next 16 (#188, #186, #189)

- Tailwind CSS upgraded to v4: PostCSS plugin moved to `@tailwindcss/postcss`,
  `@tailwind` directives replaced with `@import "tailwindcss"` + `@config` to
  preserve the existing shadcn-style TS theme; `autoprefixer` dropped (built-in).
- ESLint upgraded to v9 with `eslint-config-next` v16; legacy `.eslintrc.json`
  replaced by flat `eslint.config.mjs`. The one genuine `react-hooks/immutability`
  finding (agents page) was fixed; the 23 `set-state-in-effect` findings are
  disabled pending a dedicated refactor of the prop-to-state sync idiom.
- Next.js upgraded from 15.5 to 16.3.

### mcp constraint widened to <3 (#184)

- `mcp>=1.0,<2` broadened to `mcp>=1.0,<3` in `pyproject.toml`; `uv.lock`
  regenerated so `uv lock --check` passes. The locked mcp version is unchanged.

### Next 16 regressions fixed: lint gate and themeColor (#256, #257)

- `next lint` was removed in Next 16; `next build` no longer ran ESLint. Added
  an explicit `npm run lint` CI step and a `lint` script to `package.json`.
- `themeColor` moved from the `metadata` export to `viewport` as required by
  Next 16; `<meta name="theme-color">` is now present in the static output again.

### The API surface is versioned and frozen as a contract (#193)

- The same handlers are now served under `/api/v1/...`, and the *versioned*
  paths are the published contract: they are what `openapi.json` freezes and
  what CI checks for drift. The bare `/api/...` paths keep working as a
  compatibility alias but are hidden from the schema, so a client can at last
  tell a compatible edit from a breaking one. `/api/health` stays unversioned
  by design.

### The backend has a type gate again (#195)

- `mypy` now runs as a CI job over the tier of modules that is annotation-clean
  today (`[tool.mypy].files` in `pyproject.toml`). The list is a ratchet: widen
  it as modules are fixed. This restores `#147`'s deferred type-check item,
  which `#176` left without a follow-up.

### The generated API docs follow the token gate (#144)

- `/docs`, `/redoc` and `/openapi.json` were served without a token even when
  `LEVH_TOKEN` was set, because the gate only covered the `/api/` prefix — an
  authenticated deployment handed any anonymous caller a complete map of all
  108 routes. A browser cannot attach `X-LEVH-Token` to the `/docs` document
  request, so the surface is now withheld (404) while a token is in force, and
  restored deliberately with `LEVH_ENABLE_API_DOCS=true` on a trusted network.

### The process exposes Prometheus metrics (#145)

- `GET /api/metrics` (and `/api/v1/metrics`) publishes the in-process registry
  in text exposition format: recall/store latency histograms, the embedder
  fallback and derived-rebuild counters, and the admission-verdict
  distribution. The Docker `HEALTHCHECK` scrapes it as well, so a process whose
  metrics surface is down no longer reads as healthy.
- Every request gets a `request_id` — reused from `X-Request-ID` when it is a
  sane `alnum`/`-_.:` string under 128 chars, generated otherwise, echoed in the
  response header — and it is injected into each log record, which is what lets
  the recall → admission → store lines be stitched back together. With
  `LEVH_LOG_JSON=1` the logs are emitted one JSON object per line instead of the
  human-readable format.
- `GET /api/readyz` separates readiness from liveness: it pings SQLite, reports
  the live embedder mode and whether derived state is behind, and answers 503
  with the reasons when it is not ready.

### The supply chain is pinned and audited (#146)

- `uv.lock` pins the full backend graph and CI installs from it with
  `uv sync --frozen`, so one commit no longer resolves to a different set of
  packages weeks later; `uv lock --check` fails the build on a stale lock. The
  audit follows the lock too: `pip-audit` runs against `uv export` output rather
  than whatever pip happened to resolve that day, and Dependabot keeps both the
  lock and the npm graph current.
- Releases now carry CycloneDX SBOMs for the Python and frontend artifacts, and
  a `sast` job runs Bandit at Medium+ so a new finding cannot land under the
  gate unnoticed.

### Hook installers no longer promise a checkpoint they cannot install (#124)

- `install_claude_code_hook` and `install_universal_hook` accepted a
  `with_checkpoint` argument and silently dropped it: nothing read the
  value, the CLI never defined `--with-checkpoint` so the path was
  unreachable, and `_CHECKPOINT_TEMPLATE` had no callers. The dead
  parameter and the unused template are gone, and the module docstring no
  longer advertises a periodic-checkpoint capability these hooks do not
  provide. Recurring checkpoints remain available via `levh checkpoint auto`.

### A row the model cannot read no longer takes the store down (#267, #273)

- A store row the model rejects — an outside agent writing
  `memory_type="long_term"`, or a NULL `id` that SQLite allows on a non-INTEGER
  primary key — used to abort every startup: `EpisodicMemory.get_all()` raised
  out of `MemoryEngine.initialize()` and every other memory became unreachable.
  Such rows are now quarantined: skipped with a warning that names the row, so
  the store stays readable.
- The store now enforces the model's own contract on INSERT and UPDATE through
  triggers generated from one rules table in the schema module (id, content,
  memory_type, importance, frequency, timestamps). A rejected write names the
  column and what the model needs, and the store file is left untouched.
- A failed startup no longer leaves the process alive forever: the engine is
  published before `initialize()` and shut down in every outcome, so
  `levh serve` exits non-zero on startup failure instead of hanging on the
  open aiosqlite worker thread.

### Quarantined rows are visible, and doctor counts them the way the read path does (#270, #272)

- Every quarantine increments `levh_memory_rows_quarantined_total` in the
  Prometheus registry, and `levh doctor` fails on any row the current model
  cannot accept — so a store quietly rotting under an external writer produces
  a standing signal instead of passing a health review silently.
- The doctor count now judges rows by meaning rather than storage shape:
  `metadata` and `tags` are NULL when never set, and reading those columns raw
  made every sparse row look invalid (2 genuinely unreachable rows read as 18).
  The storage-shape-to-model conversion lives in one place —
  `server.core.db.memories.row_to_memory_dict` — shared by the query layer and
  the doctor check, with an equivalence test pinning the two together.
- `levh doctor` inspects SQLite from a running event loop, so the check no
  longer trips on the async driver it is reading through (#271).

### Structured startup and static-export polish (#284, #268)

- `levh serve` printed its startup banner with bare `print()`, so
  `LEVH_LOG_JSON=1` did not make it structured even though `logging.py`
  advertised that path. It now routes through `emit()` — verbatim when JSON is
  off, a JSON record when on — and the stale docstrings describe what `emit()`
  is actually for (#284).
- The static-export logo opts out of `no-img-element` explicitly, so the
  frontend lint gate stays green without a blanket rule change (#268).

### Dependency and CI maintenance

- Dependabot bumps across the frontend graph (vitest 2 → 5 with a vite 6.4
  floor, jsdom 25 → 30, recharts 2 → 3, `@types/node` 20 → 26, lucide-react,
  `@testing-library/jest-dom`) and the workflow graph (`actions/setup-node`,
  `actions/setup-python`, `actions/upload-pages-artifact`,
  `astral-sh/setup-uv`), plus dependabot rules that stop it opening major
  TypeScript and ESLint bumps that would need a migration of their own.

## 2.31.0

### Now installable, offline-first (PWA) (#86)

- LEVH can be *installed as a standalone app*: `manifest.webmanifest` (name,
  theme color, maskable 192/512 icons), an offline-first service worker
  (`sw.js`, static assets cache-first, shell network-first with an offline
  fallback, API/MCP passthrough) and deferred registration
  (`pwa-register.js`).

### Findings inbox — LEVH reports what it noticed, a human decides (#83)

- A new inbox where internally-noticed items surface instead of disappearing.
  The dashboard lists them under **Findings**; each can be accepted
  (`/api/findings/{id}/decide`) or left. Nothing is auto-applied or deleted.

### A safer, quieter librarian (#84)

- Removed the librarian's shell authority and resolved the LLM endpoint once
  at startup instead of per unit of work.
- Provider quota refusals are now explained (model/supplier 429) instead of
  hidden, and active agents are no longer mislabelled as silent.
- Watchdog/event-loop robustness fixes.

### Continuity briefs for every agent (#81)

- Auto-brief and non-repeating auto-summary for all agents; a
  `get_continuity_brief` MCP tool with auto-inject, and the brief now leads
  with the last checkpoint.

### The embedder tells you when it degrades

- `GET /api/config` now reports `requested_embedder_mode` alongside the
  effective `embedder_mode`, plus `embedder_fallback_reason` when an
  `auto` → hash fallback happens, so degraded scoring is never silent.

### Build & reliability

- Pinned `mcp<2` (the 2.x SDK renamed `FastMCP` to `MCPServer`), fixing CI.
- Anchored the frontend workspace root (`outputFileTracingRoot`) so a stray
  `package-lock.json` in a user's home can no longer break local `@/*`
  alias resolution.
- Docs/README hygiene: removed roadmap, demo assets, and stale references.

## 2.30.0

### Universal Agent Tracking System

- **Track any AI agent.** `server/core/agent_tracker.py` monitors agent activity
  across sessions — heartbeats, tool calls, memory usage — without requiring
  agent-specific integrations.
- **Auto-heartbeat.** Agents automatically send periodic heartbeats via
  `agent_heartbeat.py`, so the server always knows which agents are active.
- **Agent Activity dashboard.** New `/agents/` page shows real-time agent status,
  recent activity, and performance metrics.
- **Agent collaboration tools.** `server/tools/agent_tracking.py` provides MCP
  tools for agents to discover and coordinate with each other.
- **Auto-connect hooks.** `server/commands/universal_hooks.py` generates
  agent-specific configs that auto-connect to LEVH on startup and inject a
  continuity brief with recent sessions, pinned memories, and guard rules.

### Frontend UX Redesign

- **Memory Quick Add FAB.** Floating action button with template picker for
  decisions, conventions, context, and insights. Modal-based form with tag
  chips, project selector, and importance slider.
- **Improved Memories page.** Prominent search bar, clickable tag cloud,
  color-coded type indicators, skeleton loading, and better empty states.
- **Visual Connectors.** Card grid grouped by category (Files, Productivity,
  Notes, Development) with icons, descriptions, and sync status.
- **Client selector cards.** Visual cards for Claude Desktop, Claude Code,
  Cursor, Windsurf, and VS Code (Cline) with copy-to-clipboard.
- **New CSS components.** FAB, template, tag, skeleton, memory, connector,
  and client card styles with full dark mode and responsive support.

### The admission gate stops losing what it will not decide

- **A `review` verdict now holds the candidate instead of dropping it.** The
  gate has four verdicts; three had a destination and `review` did not. The
  caller was told the memory was not stored, and the content was gone — while
  the docstring said "hold for a human". `reject` and `review` are not the same
  refusal: `reject` is the gate deciding (too short, or a near-exact duplicate
  of something already remembered), `review` is the gate *declining* to decide,
  which is exactly the case where the difference may be the part worth keeping.
  Held candidates live in a new `held_memories` table, readable at
  `GET /api/memories/held` and settled with
  `POST /api/memories/held/{id}/admit` or `.../discard`. A held row is not a
  memory: no embedding, no decay, and it never answers a recall. Admitting one
  reproduces the memory you originally asked for — importance, tags, session,
  project, source and type all survive the detour. Secrets are redacted before
  holding, because a queue a person reads later is no place for a live
  credential.

### Backups carry the files they promised

- **A portable backup now contains the bytes of every attachment LEVH owns.**
  Attachment rows travelled as a path, a hash and a size; restoring on another
  machine wrote the same absolute path back, so the record looked restored while
  the file it named was not there. For a file uploaded through LEVH that is data
  loss — no other copy exists. A file you attached from your own disk still
  travels as a reference: your original is the copy that matters, and a backup
  of your *memories* has no business collecting the documents around them. The
  envelope reports both counts, so the gap is stated rather than discovered on
  the day you restore, and carried bytes are checked against the recorded
  sha256 before they are written.
- **A re-broken attachment shows up as open again.** An attachment candidate's
  id is derived from the attachment, so once one had been resolved a second
  break re-used that id, the insert was refused, and the row stayed `resolved` —
  a broken file with nothing open against it. Verification's own `resolved` is
  now reopened; an open candidate is refreshed so a file that went from changed
  to missing says so; and a verdict *you* gave stands for the state you judged,
  reopening only when the signal itself is different.

### Sessions can be deleted

- **`DELETE /api/sessions/{id}`**, with the memory policy stated rather than
  assumed. `memories=refuse` (the default) deletes only an empty session and
  answers 409 with the count otherwise — tidying up a session is not a decision
  to delete the memories it produced. `detach` keeps them and drops the session
  link; `delete` removes them through the same cascade a single delete uses.
  Removing a session used to mean opening `stackmemory.db` and running SQL by
  hand, which is a write path around the product's own API.

### Fixes

- Onboarding writes its receipt where it can actually write. The previous check
  proved the directory could be *created*, and `mkdir(exist_ok=True)` succeeds
  as a no-op against a `.stackmemory` that already exists and is read-only — so
  the fallback never ran and the write failed instead. Writability is now proven
  by writing, and a write that fails anyway falls back at that point too. A path
  you named explicitly still fails loudly rather than being relocated behind
  your back.
- The onboarding status endpoint counts demo memories in SQL. It was loading
  every memory — content, embeddings and all — to produce one number, so the
  cost of showing a demo badge grew with the corpus it was reporting on.
- Tests read documents as UTF-8 instead of the console code page, and two tests
  no longer fail purely because the suite is busy.

### Sessions and continuity

- **Sessions start with your memory already in them.** `levh hook install
  --client claude-code` registers a Claude Code SessionStart hook, so a new
  session opens with the rules you recorded, the memories you pinned and where
  you left off — without anyone asking for them. The hook prints nothing when
  there is nothing to say and exits 0 even when LEVH is broken; a memory tool
  that stops you starting work is worse than none.
- The continuity brief now carries pinned memories and mistake-guard rules.
  Everything else in it is a keyword read of recent activity; these two come
  from the pin flag, because they are what the user explicitly said never to
  forget and must not depend on a phrase matching a list.
- `levh continue --if-any` prints nothing when there is no activity, instead
  of an empty frame.

## 2.29.0

### Mistake guard

- **A corrected mistake becomes a rule that outlives the session.**
  `record_mistake` stores it as a pinned memory — pinned memories are exempt
  from H(x,ψ) decay — plus a row in the new `violations` table recording the
  incident that taught it. Rules lead the generated context file under
  "Rules Learned From Mistakes", so the next session reads them before
  working. `list_mistakes` reads the log back.
- **Readable by a person, not only an agent.** `GET /api/guard/rules`,
  `GET /api/guard/violations`, `POST /api/guard/mistakes`, and a "Mistake
  guard" page in the dashboard under Intelligence.
- Deliberately not included: deciding whether a *proposed* action violates a
  rule. That runs in front of every tool call and needs a latency budget and
  a false-positive story that recorded rules can inform but this layer cannot
  assume.

### Connectors and clients

- `local_files` no longer chunks by default. Each file becomes one memory
  regardless of size; pass `chunk_size` in the connector config to opt back
  into splitting large files (with `overlap`, default 200).
- **Upload calendar, mailbox and transcript files from the dashboard.**
  Importing used to require typing an absolute filesystem path while the JSON
  import on the same page used a file picker. Browsers expose a file's
  contents but never its path, so the bytes are uploaded and the server
  returns the path to import from. The stored file is named from an
  identifier, never from the request.
- **Five more MCP clients:** jcode, omp (oh-my-pi), opencode, Codex and
  Hermes. Three of them never read the JSON shape LEVH emitted — opencode
  uses a different schema, Codex uses TOML, Hermes uses YAML — so config
  generated the old way was silently ignored. Output is now format-aware and
  verified with each format's own parser.

### Scaffolding

- **`levh mcp init <name> --with-memory`** writes a working FastMCP server
  that imports the installed package and shares this database, so a memory
  stored through it appears in the dashboard too. `--deploy fly|railway|
  render|docker` adds a deploy config; all four point `SQLITE_DB_PATH` at a
  persistent volume, because an ephemeral filesystem would start every
  restart with an empty memory.

### Fixes

- **Public demo mode kept its search.** `recall` POSTs because it carries a
  query, so the blanket "block every mutating method" rule left the demo
  without memory search while the WebSocket path allowed the same action.
  Recall is allowed again with reinforcement forced off, so an anonymous
  search cannot reshape a shared store. 19 tests now lock the boundary that
  previously had none.
- **`levh sync` no longer echoes credentials.** Connector config carries
  tokens and API keys, and an exception message is written by the connector
  or its HTTP client — which put the URL, credentials and all, into the
  error that was printed verbatim. Supplied values are stripped from the
  message. A malformed `--config` pair is reported without repeating it.
- **API errors say what went wrong** instead of rendering `[object Object]`.
- **The dashboard's popovers are opaque again** — a second Tailwind config
  was shadowing the first and dropping the theme tokens.
- **`python -m server.cli --version`** derives from package metadata rather
  than a second hard-coded semver.
- `audit_secrets` returns `secret_types`, named after the detector labels it
  actually holds; it never returned the credential it matched.

### Internal

- The five largest files were split by responsibility, with public surfaces
  unchanged and verified: `memory_engine.py` 2829 → 290, `cli.py` 1920 → 273,
  `api.py` 1782 → 237, `database.py` 1242 → 274, and the settings page
  1226 → 53. Route table, engine methods, database methods and CLI
  subcommands all diff clean before and after.
- `LEVH_TOKEN` and `LEVH_PUBLIC_DEMO` are read at call time instead of being
  frozen at import, so two modules can no longer disagree about whether
  writes are allowed.

## 2.28.0

### Launch remediation: all four Gate 0A P0 findings closed

- **Remote access requires a token.** Standalone MCP SSE now enforces
  `LEVH_TOKEN` like every other transport; the REST API, dashboard and
  WebSocket reject tokenless non-loopback peers directly in the ASGI layer
  (bypassing the CLI no longer bypasses the check). `LEVH_ALLOW_REMOTE_WITHOUT_TOKEN`
  is the explicit, documented escape hatch for deployments (like Docker
  Compose) whose network boundary is enforced elsewhere.
- **Outbound LLM calls require explicit opt-in.** An ambient `OPENAI_API_KEY`
  no longer activates Ask, session summaries, consolidation, or transcript
  ingest on its own — set `ANSWER_MODE=llm` / `SUMMARY_MODE=llm` per feature.
  `GET /api/config` reports the effective posture.
- **Content updates go through the admission gate.** `update_memory` used to
  embed and persist new content with no redaction and no minimum-length
  check; secrets typed into an edit are now redacted exactly as they are on
  create, before the text ever reaches the embedder.
- **Live peers observe writes without a restart.** Two processes (or engine
  instances) sharing one SQLite file — the real deployment shape, e.g. Claude
  Desktop plus the dashboard — now see each other's create/update/delete
  immediately. `recall()` checks SQLite's own `PRAGMA data_version` and
  refreshes its cache only when a peer actually wrote.
- Fixed MCP `serverInfo.version` reporting the `mcp` SDK's version instead of
  LEVH's own, and MCP tool output leaking raw enum reprs (`MemoryType.EPISODIC`
  instead of `episodic`) into recall/search/list/store/session text.
- Added `levh tune`: an offline, cross-validated fitter for the H(x,ψ)
  scoring weights. Reports what a fitted weight set is actually worth on a
  labelled query set and recommends keeping the shipped defaults when the
  gain doesn't survive leave-one-group-out validation. Changes no runtime
  behavior on its own.
- Restructured the README into a landing page; moved full reference material
  (MCP tools, REST API, CLI, connectors, configuration) into `docs/`.

Full suite: 596 passed, 0 xfailed.

## 2.27.2

### Human and agent memory positioning

- Updated package, API, CLI, README, landing-page, and launch metadata to
  describe LEVH as a local-first memory layer for AI agents and humans.
- Added `levh --version` for standard CLI release identification.

## 2.27.1

### License metadata alignment

- Published the project metadata under GNU Affero General Public License v3.0
  or later (AGPL-3.0-or-later), matching the repository license.

## 2.27.0

### Full rename to LEVH

- Added the `levh` CLI as the primary command; `stackmemory` remains a
  deprecated compatibility alias with a warning.
- Added `LEVH_*` environment variables with `STACKMEMORY_*` fallback support.
- Updated generated MCP configs, dashboard text, README, and documentation to
  use LEVH-facing names.

## 2.26.8

### Release consistency and operational hardening

- Enforced local-first automatic embedding selection; cloud embeddings now
  require explicit opt-in.
- Added SQLite durability, migration, FTS, timeout, rate-limit, backup, and
  connector timeout hardening.
- Added release version consistency checks across the server, frontend, and
  packaged dashboard.

## 2.26.7

### Premium dashboard themes

- Added two production themes: **Aurora Glass** and **Deep Space**.
- Rebuilt the dashboard around live StackMemory data: system pulse, memory metrics, knowledge constellation, briefing, conflicts, review queue, people, and activity.
- Upgraded the global shell, navigation, search, quick capture, cards, inputs, and responsive behavior.
- Normalized six environment-specific npm tarball URLs to the official `registry.npmjs.org` registry so clean Docker builds are portable.
- Preserved all existing local-first, MCP, REST, onboarding, review, and memory workflows.

## 2.26.6

Operational Privacy & Durability hardening — closes the post-RC review gaps
without adding a memory feature.

- `EMBEDDER_MODE=auto` is now strictly local-first. An ambient
  `OPENAI_API_KEY` can no longer silently select remote embeddings; OpenAI
  embedding requires explicit `EMBEDDER_MODE=openai`.
- File-backed SQLite stores now use WAL mode, a configurable busy timeout,
  foreign keys and `synchronous=NORMAL`. Doctor reports the live journal,
  timeout, numbered schema version and FTS state.
- Added monotonic `PRAGMA user_version` migrations and an FTS5 index with
  insert/update/delete synchronization. Text filtering uses FTS relevance and
  safely falls back to `LIKE` on SQLite builds without FTS5.
- The optional token gate now uses constant-time comparison plus dependency-free
  per-client authentication/API rate limits. These limits are process-local and
  do not replace a reverse proxy for distributed deployments.
- Destructive replace restore creates a permission-restricted online SQLite
  safety backup before changing an existing file database; backup failure blocks
  the replace operation.
- GitHub and Notion connector clients now carry explicit connect/pool/read/write
  timeout defaults, preventing an omitted per-request timeout from hanging the
  service indefinitely.
- Docker's existing non-root user, health check and loopback-only Compose
  publication are now regression-tested alongside the new operational controls.

## 2.26.5

Black-Box Release Candidate Validation — closes the fifth comprehensive-audit
loop and adds no product feature.

- Added real MCP protocol subprocess tests for stdio and SSE: initialize, exact
  minimal-profile tool discovery, store, recall and clean shutdown are exercised
  over transport boundaries rather than direct function calls.
- Golden evaluation fixtures now ship inside the wheel, so `stackmemory eval run`
  works from an installed package with no source checkout or hidden tests path.
- Release validation covers clean frontend export, source and installed-wheel CLI,
  API health, MCP stdio/SSE, deterministic evaluation, deletion/privacy matrix,
  wheel metadata and forbidden-artifact checks.
- Docker runtime smoke remains environment-dependent; the default image/compose
  contract is tested statically and Docker unavailability is reported rather than
  misrepresented as a pass.

## 2.26.4

Connector & Runtime Robustness hardening — closes the fourth comprehensive-audit
loop without adding a connector or memory algorithm.

- Local-file connector rejects non-progressing chunk configurations, enforces
  `chunk_size > 0` and `0 <= overlap < chunk_size`, guarantees cursor progress,
  and refuses symlinked files that resolve outside the configured root.
- Legacy naive timestamps are normalized to UTC in trust recency scoring instead
  of crashing aware/naive datetime subtraction.
- Every newly embedded or re-embedded memory records provider, model, dimension,
  requested mode and provenance schema version. Gated JSON import discards
  untrusted vectors and replaces their provenance with the active local receipt.
- Doctor now detects mixed stored embedding dimensions and warns that incompatible
  vectors can be omitted from recall until re-embedded; homogeneous stores report
  the active dimension cleanly.
- Added robustness tests for chunk invariants, symlink escape, near-max overlap,
  naive timestamps, embedding receipts and gated import re-embedding.

## 2.26.3

Delete, Restore & Derived-State Integrity hardening — closes the third
comprehensive-audit loop without adding product features.

- Hard-delete now removes the primary memory plus entity links, persisted trust
  scores and every conflict candidate in one SQLite transaction; deletion audit
  proves absence across runtime, primary and derived layers and prunes orphan
  entities. Session memory counts are refreshed after deletion.
- Backup restore is now two-phase and fail-closed: every memory/session record and
  duplicate identity is validated before a replace can clear current data, the
  merge/replace is one transaction, and failures roll back with existing data
  intact. Caches, entity graph, conflicts, trust and session counts are rebuilt
  from committed SQLite state after restore.
- Mutations mark materialized entity/trust/conflict views dirty; the first derived
  read performs one deterministic reconciliation. Content edits remove obsolete
  entity links and stale open conflict candidates, while pin/review/feedback
  changes invalidate cached trust breakdowns.
- Consolidation lineage now stores source IDs, timestamps and SHA-256 receipts
  instead of a second undeletable copy of source content. Summaries derived only
  from demo memories remain demo-tagged for safe cleanup.
- Added integrity tests for complete purge, non-destructive malformed restore,
  post-restore rebuild, stale-conflict pruning, entity reconciliation, trust
  invalidation and session-count correctness.

## 2.26.2

Admission & Privacy Integrity hardening — all default user-facing write paths
now pass through the deterministic admission gate before persistence.

- REST, WebSocket, MCP `store_memory`, CLI `capture`, legacy connector imports,
  and JSON imports now redact secrets and reject/review low-quality or duplicate
  content before it reaches SQLite. Explicit REST `force=true` remains an
  audited override; WebSocket and MCP do not expose an implicit bypass.
- Stored admission receipts now include machine-readable reason codes, duplicate
  similarity, redaction evidence, and override status. Secret-audit previews are
  redacted and never echo the detected secret.
- User JSON imports preserve portable lifecycle metadata but discard untrusted
  embeddings, recompute vectors locally, persist to SQLite before updating
  process caches, and return an explicit imported/redacted/duplicate/held/error
  breakdown. Backup restore retains its separate trusted-state path pending the
  transactional restore hardening loop.
- Non-loopback `serve` binds now require `STACKMEMORY_TOKEN`; Docker publishes
  only on `127.0.0.1` by default and runs as a non-root user.
- Added adversarial ingress tests covering REST, MCP, CLI, JSON import, secret
  preview leakage, non-loopback binding, container defaults, and ghost-cache
  prevention.

## 2.26.1

Config & Clean Release hardening — closes the first comprehensive-audit loop
without adding product features.

- Added one canonical runtime resolver with the precedence `explicit override →
  environment → .stackmemory/config.json → defaults`. CLI, API, MCP, doctor,
  onboarding, generated client configs, and default `MemoryEngine()` creation
  now resolve the same database/embedder/runtime settings.
- Custom database paths created by `stackmemory init` / `stackmemory setup` are
  used by later `capture`, `serve`, doctor, API and MCP processes instead of
  silently falling back to `./stackmemory.db`. Relative paths are resolved from
  the working directory; malformed present config fails clearly.
- Replaced the React-19-incompatible `lucide-react` / `next-themes` versions
  with compatible releases and removed every `--legacy-peer-deps` bypass.
- Release, CI and Docker now use the same clean `npm ci` lockfile contract; the
  release pipeline always discards warmed `node_modules`, applies a bounded
  build timeout, disables Next telemetry, and asserts `out/index.html`.
- Added Node/npm support metadata (`.nvmrc`, `engines`, `packageManager`) and
  regression tests for runtime-config precedence, cross-process DB-path
  consistency, MCP config consistency and frontend peer compatibility.

## 2.26.0

First-Run Onboarding & Product Polish — no new memory algorithm, connector,
LLM adapter, cloud service, or MCP tool. This release turns the existing local
product into a clear demo-or-real setup path.

- **`stackmemory setup`**: deterministic first-run command with `--demo`,
  `--real`, `--status`, `--client`, and `--profile`. It initializes storage
  without destructive reset, generates one focused MCP config under
  `.stackmemory/mcp/`, prints exact next commands, and writes a privacy-safe
  local onboarding receipt containing configuration/status metadata only.
- **Computed onboarding readiness**: `GET /api/onboarding/status` derives first
  run, memory count, demo state, MCP configuration state, profile counts,
  dogfood state, and the recommended next step from real local state — not a
  manually maintained UI flag.
- **Two-path dashboard onboarding**: Try deterministic demo data or store and
  recall a real first memory through the existing pipeline. The card can
  generate client/profile MCP configs, explains that profiles are not a
  security boundary, and shows local/off-by-default dogfood behavior.
- **Demo-data provenance and cleanup**: demo memories remain marked
  `metadata.demo=true`, carry a visible badge, and can be removed through an
  explicit confirmed action that purges only demo-tagged memories, preserves
  real memories, verifies deletion residue, and rebuilds derived graph/trust
  state.
- **Doctor polish**: database writability, packaged dashboard, MCP registry,
  dogfood state and journal discovery, memory count, and onboarding
  recommendation are now reported as PASS/WARN/FAIL. An empty database is a
  first-run WARN, not a failure; dogfood being off is informational.
- **Privacy constraints**: no remote telemetry, no raw memory/query content in
  the receipt, no sensitive absolute paths in onboarding API output, and no
  network requirement.

## 2.25.2

Dogfood Journal Path Consistency — the live engine provider and
`dogfood status`/`export` now use one resolver with the precedence
`--journal → DOGFOOD_JOURNAL_PATH → SQLITE_DB_PATH sibling → cwd`. This closes
the case where a service wrote beside the database while the CLI reported an
empty journal from the current directory.

## 2.25.1

Dogfood Runtime Wiring — the 2.25 independent audit found the dogfood journal
existed but nothing attached it on the live path. This narrow patch closes
that gap; no new product surface.

- **Opt-in live instrumentation**: `STACKMEMORY_DOGFOOD_ENABLED` (default
  **off**). When set, the shared engine provider (`server/core/engine_provider.py`)
  attaches the dogfood journal to the process-wide engine, so the REST API /
  `serve`, MCP stdio, and MCP SSE transports all journal automatically. The
  journal defaults to `dogfood_events.jsonl` next to the SQLite database;
  `DOGFOOD_JOURNAL_PATH` overrides.
- **Product-surface events**: the engine now emits `briefed`,
  `meeting_prepped`, and `trust_viewed`, and the journal listener maps
  those plus the existing `reviewed` / `demo_seeded` events to
  `briefing_opened`, `meeting_prep_opened`, `trust_viewed`,
  `review_keep/reinforce/weaken/forget`, and `seed_demo_completed` — so
  time-to-first-briefing / meeting-prep and the review distribution fill in
  from real usage, not just manual `record()` calls.
- **Double-attach guard**: `DogfoodJournal.attach()` is idempotent per engine
  (second attach is a no-op) — events can't be double-journaled.
- **Honest `duplicate_rate`**: the admission gate now returns machine
  `reason_codes` (`too_short`, `duplicate_exact`, `duplicate_near`,
  `secrets_redacted`, `admitted`) and the evaluator counts duplicates by
  those codes instead of assuming every reject/review is a duplicate.
- **Metric scope named**: `low_trust_count` → `checked_low_trust_count`
  (only memories a fixture checks via `expected_trust_labels`).
- Unchanged rules: no network, no cloud telemetry, no raw memory content in
  the journal or any export. New tests: `tests/test_dogfood_wiring.py`.

## 2.25.0

Memory Evaluation & Dogfood Gate — a way to measure the memory system against
itself before deciding whether it's actually helping, plus a local usage
journal so that judgment can be based on real signals instead of vibes.

- **Golden-fixture evaluation** (`server/core/evaluation.py`): runs 9 fixture
  scenarios (`tests/fixtures/evaluation/*.json`) through the real pipeline —
  admission gate → store → trust recompute → conflict detection → recall →
  review — entirely offline, no LLM, no mocks. Metrics: recall hit@1/hit@3/MRR
  plus forbidden-supersession violations (a superseded fact outranking its
  replacement), admission accept/review/reject/redaction/duplicate rates,
  conflict-candidate precision/recall/false-positive count (one fixture,
  `09_conflict_false_positive_guard.json`, deliberately measures a known false
  positive rather than hiding it), lifecycle review distribution + fading
  recovery rate, and seed-demo completion. Deterministic run-to-run for a
  given fixture set + embedder mode (hash embedder, fixture keys stand in for
  generated ids — no timestamps or uuids in the report). The report contains
  fixture keys, scenario names, labels, and numbers only — never the raw
  memory content that was stored.
- **`stackmemory eval run [--fixtures --embedder-mode --output]`** runs the
  evaluation and writes a JSON report (default `eval_report.json`); **`stackmemory
  eval report`** prints the last written one.
- **Local dogfood journal** (`server/core/dogfood.py`): an append-only JSONL
  file (`dogfood_events.jsonl`, path overridable via `DOGFOOD_JOURNAL_PATH`) of
  coarse usage events from a whitelisted event-type and attribute set — no
  content, no query text, ever, rejected at the API boundary. No network I/O,
  no default telemetry: nothing is recorded unless the running install
  attaches the journal, and nothing is sent anywhere. **`stackmemory dogfood
  status`** prints the aggregate view (event counts, time-to-first-value,
  recall-feedback rate, review distribution). **`stackmemory dogfood export
  --output report.json`** is an explicit user action that writes only the
  aggregate report — raw event lines never leave the journal file on their
  own.
- **No fabricated benchmark numbers**: this changelog and the README
  deliberately carry no specific metric values (no "hit@1 = 0.86" style
  claims). Every number in an evaluation report is tied to the fixture set
  version that actually produced it (`evaluation_version: memory-eval-v1`,
  recorded alongside the installed `stackmemory` version) — quote numbers only
  from a real `stackmemory eval run`, never from memory.
- **MCP tool profiles are not a security boundary**: `minimal`/`work` exclude
  destructive admin tools (`restore_backup`, `purge_memory`, `redact_secrets`,
  `forget_memory`, and other `admin`-tier tools) from what's *advertised* to a
  client, but that's tool-discovery surface reduction for selection accuracy —
  not access control. A client on any profile still talks to the same engine
  instance; profiles don't authenticate or authorize anything.

## 2.24.0

Demo Reliability & MCP Surface Gate — harden the first-run demo, the conflict/
trust flow, and the MCP tool surface before adding any LLM contradiction adapter
(deliberately deferred: current research favors deterministic, retrieval-aware
conflict handling over LLM judgment, so the offline core stays intact).

- **MCP tool profiles**: advertising all 59 tools to a client hurts tool-selection
  accuracy, so tools are grouped into cumulative profiles —
  `minimal` (5) ⊂ `work` (15) ⊂ `admin` (54) ⊂ `full` (59). Selected via
  `STACKMEMORY_MCP_PROFILE`; a register-time filter advertises exactly the
  profile's tools without touching any of the 39 tool modules. New
  `server/tools/profiles.py`. The **server's unset default stays `full`** (no
  surprise tool loss on upgrade), while **generated configs default to `work`**.
- **`stackmemory mcp config --profile <name>`** and a new **`stackmemory mcp
  profiles`** command that lists the bands and their tool counts. Generated
  configs now carry `STACKMEMORY_MCP_PROFILE`.
- **5-minute demo doc** (`docs/demo/5-minute-demo.md`): install → `seed-demo` →
  `serve` → tour of briefing / entities / trust / the one conflict / insights →
  MCP recall, all offline.
- **Conflict-eval fixture**: locked the seeded demo to exactly one meaningful
  conflict candidate (the Atlas deadline), no spurious "use/use" collision, a
  shared person entity, trust context present, and — critically — a *candidate*
  not a verdict (never auto-resolved, confidence < 1.0). Plus deterministic
  seed-count locks and full profile coverage in `tests/test_mcp_profiles.py`.
- **README alignment**: the quickstart and the dashboard empty state now describe
  the same `install → init → seed-demo → serve` path; MCP-tools section documents
  profiles.
- **Release artifact hygiene**: the release zip now also excludes `*.tsbuildinfo`,
  `*.db`/`-wal`/`-shm`, `*.log`, `.env`, and `logs/` (keeps `.env.example`), and
  the pipeline fails if any forbidden artifact slips into the zip.

No LLM adapter, no new connectors, no network requirement; MCP tool count
unchanged at 59.

## 2.23.1

Onboarding — a first run no longer stares back with empty states. Ships a
deterministic demo corpus and a "try it in 5 minutes" path.

- **`stackmemory seed-demo`**: loads a small, self-consistent slice of a
  fictional engineer's work life (4 people, 2 organizations, 2 projects, 3
  decisions, 3 tasks, meetings, and **one genuine conflict candidate** — a
  disputed Atlas deadline) into an empty store. Every memory flows through the
  real store path and is backdated from its age, so the forgetting curve,
  review queue, briefing, trust breakdown, entity graph, and conflict review
  all light up immediately. Refuses to run on a non-empty store unless
  `--force`.
- **`POST /api/seed-demo`** and `api.seedDemo()` expose the same seed to the
  dashboard.
- **Empty-state onboarding** on the dashboard home: when the store is empty, a
  "Load demo data" button seeds the corpus in place (no reload) plus a
  "try it in 5 minutes" quickstart pointing at Briefing, Meeting Prep, and
  Conflicts.
- New `server/core/demo_data.py` holds the corpus as pure, declarative data;
  `MemoryEngine.seed_demo()` orchestrates ingest → entity reindex → trust
  recompute → conflict detection. Covered by deterministic seed-count locks.

## 2.23.0

Authenticated dashboard + a deterministic, one-command release pipeline. The
backend token gate (added earlier) now has a first-class dashboard story, and
the release drift that produced 2.22.1's recovery can no longer happen silently.

- **Token-aware dashboard**: when the server is started with `STACKMEMORY_TOKEN`,
  the dashboard now works end-to-end. Every `/api/*` call carries the
  `X-StackMemory-Token` header and the `/ws/memory` WebSocket appends `?token=`
  (browsers can't set WS headers), both sourced from a small SSR-safe token store
  (`frontend/src/lib/token.ts`, localStorage).
- **Auth gate**: a new `AuthGate` wraps the routed content. It reads
  `GET /api/health.auth_required` (health is never gated) and, only when the
  server requires a token and none is stored, shows a token-entry card. A health
  hiccup never blocks the app.
- **Settings → Server access token**: view whether a token is stored, save a new
  one, or clear it — stored locally in the browser, needed only when the server
  sets `STACKMEMORY_TOKEN`.
- **`/api/health` reports `auth_required`** so the frontend can detect up-front
  whether a token is required.
- **Deterministic release pipeline** (`scripts/release.py`): one command runs
  bump → clean `next build` → sync into `server/dashboard` → **version-consistency
  assertion** → wheel + `twine check` → source zip, in that order. Building
  *after* the bump makes the 2.22.0 "packaged dashboard lags source" drift
  structurally impossible; `--check` verifies consistency on its own. Covered by
  `tests/test_release_pipeline.py`.
- **next.config fix**: removed the invalid top-level `outputFileTracing` key that
  Next 15.5 warned about (static export never runs file tracing).

## 2.22.1

Recovery release — fixes three Trust-card UI defects found in an external audit of
2.22.0, and closes the release-pipeline gap that shipped a stale dashboard build.

- **Trust card refreshes after actions**: pin/unpin, reinforce, and mark-stale now
  re-fetch the trust breakdown, so the displayed confidence can't go stale mid-session.
- **Stale-response guard**: switching memories while a trust fetch is in flight can no
  longer show memory A's trust under memory B (request-identity check on every update).
- **Error state is reachable**: a failed trust fetch now shows "Could not load trust
  score." instead of silently hiding the whole card.
- **Release pipeline fix**: 2.22.0's packaged dashboard still displayed v2.21 because
  the frontend build ran *before* the version bump. Order corrected (bump → build →
  sync → assert), and new packaging tests (`tests/test_packaging.py`) now assert that
  pyproject, `server/api.py`, the sidebar source, and every file in the **packaged**
  dashboard agree on the version — so this class of drift fails the suite instead of
  shipping.

## 2.22.0

Trust & Graph UI deepening — surfaces the signals the last few releases built, in the
dashboard. Frontend-only; no API, engine, or tool changes (still 59 MCP tools).

- **Memory detail drawer** now shows a **Trust** card: a colored confidence pill
  (label-tinted), a bar per component (source / corroboration / review / recency, minus a
  risk bar), the top explanation lines, and an amber warning row when the memory has an
  open or confirmed **conflict candidate**.
- **Graph page** gains an inline-SVG **relationship mini-map** in the entity detail view:
  the selected entity at the centre with its co-occurring entities as satellites, edge
  weight scaled by how many memories they share, nodes colored by entity type; clicking a
  satellite navigates to it.
- **Insights page** gains a **Trust distribution** card: a "Recompute trust" button, a
  by-label bar chart (high → very_low, consistent colors), and a "lowest-trust memories"
  list.
- New shared `frontend/src/lib/trust-ui.ts` (label → color helpers) keeps trust colors
  consistent across the drawer, graph, and insights.

## 2.21.0

Conflict Candidates — deterministic, offline flagging of memories that MIGHT disagree,
for human review. **Not** LLM contradiction detection, **not** a truth engine, **never**
auto-deletes: it only surfaces candidates and lets a human decide. Signal, not verdict.

- **Core** (`server/core/conflict.py`): `opposing_signal(a, b)` detects an opposing
  surface pattern between two texts — an **antonym** ("approved" vs "rejected", "main" vs
  "prod"), a **negation** ("is X" vs "is not X"), or an **attribute_value** clash (same
  key, different value: "use npm" vs "use pnpm", "budget is 30k" vs "50k", "meeting at
  10:00" vs "14:00"). Curated antonym list + narrow regex — no broad NLP, no LLM.
- **Engine**: `detect_conflict_candidates()` pairs memories that **share an entity** (via
  the entity graph) AND show an opposing signal, storing each as a candidate (idempotent —
  never resets an already-reviewed one). `list_conflict_candidates(status)` and
  `review_conflict_candidate(id, action)` with actions dismiss / confirm / resolve_keep_a /
  resolve_keep_b / mark_both_valid / human_review. No memory is ever auto-deleted;
  resolve_keep_* only weakens the not-kept memory as an explicit user choice.
- **Trust integration**: an open conflict adds a small **risk** signal to the trust score
  (+0.15), a confirmed one more (+0.25), a dismissed one none — a candidate lowers
  confidence pending review, it never proves a memory wrong. Both memories' trust scores
  are cited in the candidate's explanation.
- **Storage**: new `memory_conflict_candidates` table (status: open/dismissed/confirmed/resolved).
- **REST**: `POST /api/conflicts/detect`, `GET /api/conflicts?status=`,
  `POST /api/conflicts/{id}/review`.
- **MCP tools**: `detect_conflict_candidates`, `list_conflict_candidates`,
  `review_conflict_candidate`. **59 MCP tools** total (+3).
- **CLI**: `stackmemory conflicts detect | list | review <id> --action …`.
- **Dashboard**: new **Conflicts** page — each candidate with both memory previews, the
  signal, shared entities, and dismiss/confirm/keep-A/keep-B/both-valid actions.
- 17 new tests (`tests/test_conflict_candidates.py`), including one asserting recall
  ordering is unchanged and that the trust score is never renamed to a "truth" score.

## 2.20.0

Provenance / Trust Score — a deterministic, explainable *reliability* signal for each
memory, **separate from the H(x,ψ) recall score** and never affecting recall ranking.
This is provenance, not truth: it summarises where a memory came from and how well it's
corroborated — it does not claim the memory is factually correct. No LLM, no network.

- **Core** (`server/core/trust.py`): `confidence = 0.30·source + 0.25·corroboration +
  0.20·review + 0.15·recency − 0.10·risk`, clamped to [0,1], with a label
  (high / medium_high / medium / low / very_low):
  - **source** — base reliability by source type (human/pinned 0.85 → email 0.75 →
    unknown raw 0.45);
  - **corroboration** — how many **distinct source types** reference the same entities
    (via the entity graph); repeated memories from the *same* source can't inflate it;
  - **review** — pinning / reinforcement / positive review raise it, weakening lowers it;
  - **recency** — freshness by `created_at` (kept independent of the H-score's decay);
  - **risk** — redaction, rejected/held admission, weakening, unknown provenance.
- **Engine**: `recompute_trust_scores()` (scores + persists all), `get_trust(id)`
  (computes/caches on demand, returns an explainable breakdown with evidence +
  human-readable explanation), `list_low_trust(threshold)`.
- **Storage**: new `memory_trust_scores` table (queryable per-component + full breakdown).
- **REST**: `GET /api/memories/{id}/trust`, `POST /api/memories/trust/recompute`,
  `GET /api/memories/low-trust`.
- **MCP tools**: `memory_trust`, `recompute_trust_scores`, `list_low_trust_memories`.
  **56 MCP tools** total (+3).
- **CLI**: `stackmemory trust show <id> | recompute | low`.
- **Dashboard**: Settings → **Trust & provenance** card (recompute + label distribution +
  lowest-trust list).
- 13 new tests (`tests/test_provenance_trust.py`), including an assertion that recomputing
  trust leaves recall ordering unchanged.

## 2.19.0

Entity Knowledge Graph — persistent, queryable. Where People / Organizations / Decisions
were computed on the fly, memories are now indexed into real `entities` + `memory_entities`
tables, so "which memories mention X" and "which entities co-occur with X" run as a join
instead of a full re-scan. Deterministic, offline.

- **Extraction** (`server/core/entities.py`): `extract_entities(memory)` produces the typed
  entities a memory references — **person, organization, event, document, task** — reusing
  the people/org metadata extractors and content markers (calendar/transcript → event,
  notion/obsidian/local-files → document, action-item phrasing → task).
- **Graph store** (new `entities` + `memory_entities` SQLite tables): each entity keyed as
  `<type>:<key>`; a memory↔entity link table powers co-occurrence queries.
- **Engine**: `reindex_entities()` rebuilds the graph (idempotent); `list_entities_graph(type)`
  lists entities by mention count; `get_entity(query)` returns an entity's profile — the
  memories that mention it **and** its graph neighbours (co-occurring entities, ranked by
  shared memories); `entity_graph_stats()` counts by type.
- **REST**: `POST /api/entities/reindex`, `GET /api/entities/stats`, `GET /api/entities?type=`,
  `GET /api/entities/{id}`.
- **MCP tools**: `reindex_entities`, `list_entities`, `about_entity`. **53 MCP tools** total (+3).
- **CLI**: `stackmemory entities reindex | list [--type] | about <query>`.
- **Dashboard**: new **Graph** page — filter entities by type, click one to see its memories
  and related entities.
- 12 new tests (`tests/test_entity_graph.py`).

## 2.18.0

Hard-delete audit & redaction — the trust layer. Proves a `forget` really removed
everything, and lets you find and strip secrets that were stored before the admission
gate existed. Deterministic, offline.

- **Hard-delete audit**: `audit_deletion(id)` checks whether a memory still lingers in
  ANY layer (short-term deque, in-memory vector store, SQLite) — so a deletion is
  *provable*, not assumed. `purge_memory(id)` hard-deletes and returns the post-condition
  audit (`purged: true` only when every layer is clean).
- **Retroactive redaction**: `audit_secrets()` scans stored memories for credentials
  (reusing the admission gate's `redact_secrets`); `redact_memory(id)` strips secrets from
  a single memory in place (rewrites content, re-embeds, logs to `metadata.redaction_history`);
  `redact_all_secrets(dry_run=True)` previews or applies a bulk sweep.
- **Idempotency fix (core)**: `redact_secrets` now skips an already-redacted `key=[REDACTED]`
  value, so redacting the same content twice is a true no-op for assignment-shaped secrets
  (not just standalone tokens).
- **REST**: `GET /api/memories/audit-secrets`, `POST /api/memories/redact-all`,
  `POST /api/memories/{id}/redact`, `POST /api/memories/{id}/purge`.
- **MCP tools**: `audit_secrets`, `redact_secrets`, `purge_memory`. **50 MCP tools** total (+3).
- **CLI**: `stackmemory audit-secrets`, `stackmemory redact-secrets [--apply]`,
  `stackmemory purge <id>`.
- **Dashboard**: Settings → **Privacy & Redaction** card (scan for secrets, redact all).
- 15 new tests (`tests/test_redaction_audit.py`).

## 2.17.0

Connector Framework v2 — gate-integrated, incremental ingest. Adding capture sources is
now safe: every fetched item is routed through the Admission Gate (2.16) instead of blind
storage, so re-syncing a source doesn't pile up duplicates or leak secrets.

- **Engine**: `ingest_items(items, connector, project=None, use_gate=True)` stores a batch
  with per-item **error isolation** (one bad item can't fail the run), routes each through
  the admission gate (dedupe + secret redaction) when `use_gate`, and records the run in a
  new `connector_sync` table. Returns a breakdown: `fetched, stored, redacted, duplicates,
  held, errors`. `list_sync_state()` reports per-source bookkeeping (last-synced, totals,
  run count) so re-syncing is **incremental and reportable** ("0 new since last sync").
- **Admission core fix**: the duplicate probe now embeds the *redacted* text (what would
  actually be stored), so re-ingesting the same secret-bearing item is correctly detected
  as a duplicate instead of accumulating near-identical copies on every sync. (This also
  closes the edge case noted in 2.16.)
- **DB**: new `connector_sync` table + `record_sync` / `get_sync_state` / `list_sync_states`
  (created automatically; existing databases upgrade transparently).
- **REST**: `POST /api/connectors/sync` (v2, gate-filtered) and `GET /api/connectors/sync-state`.
  The original `POST /api/connectors/import` is kept for back-compat.
- **MCP tools**: `sync_connector`, `connector_sync_status`. **47 MCP tools** total (+2).
- **CLI**: `stackmemory sync <connector> [--config K=V …] [--no-gate]` and `stackmemory sync --status`.
- **Dashboard**: the Connectors import card gains a "Route through admission gate" toggle
  (shows stored / duplicates skipped / secrets redacted) plus a read-only Sync history list.
- 9 new tests (`tests/test_connector_sync.py`).

## 2.16.0

Memory Admission Gate — a quality gate that decides what happens to an incoming memory
*before* it is stored, so growing the number of capture sources doesn't grow the noise.
Deterministic and offline (no LLM). This is the prerequisite for expanding connectors:
first decide what gets in.

- **Core** (`server/core/admission.py`): `evaluate(content, max_similarity, …)` returns
  one of four verdicts, precedence reject > review > redact > admit:
  - **reject** — empty/too-short, or a near-exact duplicate (similarity ≥ 0.98);
  - **review** — a near-duplicate (≥ 0.90): held for a human, not auto-stored;
  - **redact** — secrets stripped before storing (`password=…`, AWS keys, private-key
    blocks, bearer / GitHub / Slack tokens → `[REDACTED]`). Normal emails are NOT
    secrets — they feed the people graph — so they're kept;
  - **admit** — stored as-is.
  `redact_secrets(content)` is a standalone, reusable helper.
- **Engine**: `evaluate_admission(content, project, min_length)` (preview, no store) and
  `admit_memory(…, force=False)` (applies the verdict; reject/review not stored unless
  forced; the verdict is recorded in `metadata.admission`).
- **REST**: `POST /api/memories/evaluate-admission` and `POST /api/memories/admit`.
- **MCP tools**: `evaluate_admission`, `admit_memory`. **45 MCP tools** total (+2).
- **CLI**: `stackmemory admit "<text>" [--project P] [--force]`.
- **Dashboard**: Settings → **Admission Gate (preview)** card — paste text, see the
  verdict, reasons, and redacted preview (read-only, never stores).
- 20 new tests (`tests/test_admission.py`).

## 2.15.0

Spaced-Repetition Review — roadmap Phase 5. Closes the memory lifecycle loop:
store → recall → decay → **review** → reinforce / weaken / forget. Turns the passive
fading queue into an active, human-in-the-loop review flow. No LLM.

- **Engine**: `review_queue(threshold=0.5, project=None, limit=20)` surfaces fading,
  unpinned, un-snoozed memories with the decay context needed to decide — retention,
  stability, last-accessed, recall count, and a human-readable `reason`.
  `apply_review(memory_id, action, snooze_days=7, reason="")` applies one of six actions:
  - **keep** — reset the decay clock (mild reinforcement), no stability change;
  - **reinforce** — strong stability boost (uses the existing reinforce path);
  - **weaken** — lower stability so it fades faster (existing negative-feedback path);
  - **pin** — never decays, never auto-forgotten;
  - **forget** — remove via the existing forget path;
  - **snooze** — push the next review out by `snooze_days`.
  Every decision is recorded auditably in `metadata.review` + `metadata.review_history`.
- **REST**: `GET /api/memories/review` (declared before `/{memory_id}` to avoid path
  shadowing) and `POST /api/memories/{memory_id}/review`.
- **MCP tools**: `list_review_memories`, `review_memory`. **43 MCP tools** total (+2).
- **CLI**: `stackmemory review list` and `stackmemory review apply <id> --action …`.
- **Dashboard**: new **Review** page — a card per fading memory with Keep / Reinforce /
  Weaken / Pin / Snooze / Forget buttons.
- 18 new tests (`tests/test_spaced_repetition.py`): queue selection, pinned & snooze
  exclusion, each action's decay effect, audit history, route-shadowing, API & MCP flows.

## 2.14.0

Memory Consolidation — roadmap Phase 5, deepening the human-memory model. Models how
sleep compresses many similar episodes into a durable gist: clusters of related older
memories collapse into one consolidated memory, and the raw episodes fade from active
recall.

- **Engine**: `consolidate_memories(similarity_threshold=0.82, min_age_days=7,
  min_cluster_size=2, project=None, dry_run=True)`. Unlike `dedupe` (removes
  near-identical duplicates at a high threshold, keeps one verbatim), consolidation uses
  a *lower* threshold to group **related** memories and replaces each cluster with an
  LLM/extractive summary. Safeguards: pinned and recent (< `min_age_days`) memories are
  never touched, and already-consolidated summaries aren't recompressed. The originals
  are preserved inside `metadata.consolidated_from`, so nothing is lost — they're
  archived, not deleted.
- **REST**: `POST /api/memories/consolidate-similar` (dry-run preview or apply).
- **MCP tool**: `consolidate_similar` — preview clusters, then apply. **41 MCP tools**
  total (+1). (Named distinctly from the existing short-term-promotion
  `consolidate_memories` tool.)
- **Dashboard**: Settings → Data Management — **Preview consolidation** / **Consolidate**
  buttons alongside dedupe.
- 10 new tests (`tests/test_consolidation.py`): clustering, dry-run safety, pinned &
  age exclusion, archive integrity, idempotence, project filter, API & MCP flows.

## 2.13.0

Meeting Prep — roadmap Phase 3, the proactive "before you walk in" brief. This is
where the entity layers pay off: People, Decisions, commitments, and the calendar
all converge into one pre-meeting view. Deterministic and offline.

- **Engine**: `meeting_prep(query="", within_days=14)` picks the next upcoming meeting
  (an event with attendees, or a calendar/transcript memory dated in the future) — or,
  with `query`, the best-matching one — then assembles:
  - the meeting (title, time, attendees, project);
  - per attendee, **what you last discussed with them** (their recent memories, newest
    first, with an interaction count);
  - **relevant open commitments** — action items in the same project, or that name an
    attendee (reuses the shared commitment detector);
  - **recent decisions** for the meeting's project.
- **REST**: `GET /api/meeting-prep?query=&within_days=`.
- **MCP tool**: `meeting_prep` — a readable MEETING / WHO YOU'RE MEETING / OPEN
  COMMITMENTS / RECENT DECISIONS brief. **40 MCP tools** total (+1).
- **Dashboard**: new **Meeting Prep** page — search a meeting or auto-load the next one,
  with attendee context, commitment, and decision cards.
- Refactor: extracted a module-level commitment pattern + `_first_marker_sentence`
  helper and an `_event_when` timestamp helper, shared by meeting-prep (briefing keeps
  its own tested copy).
- 12 new tests (`tests/test_meeting_prep.py`).

## 2.12.0

Encrypted backup & restore — roadmap Phase 0 (security & durability). A StackMemory
store can hold a person's entire work-life memory, so it must be portable and
protectable at rest.

- **Full snapshot**: `engine.backup()` captures every memory *with its complete decay
  state* (stability, recall counts, importance, pins, metadata) plus every session into
  one self-describing envelope. `engine.restore(snapshot, replace=False)` merges by
  default (same-id rows overwritten) or, with `replace=True`, wipes first so the store
  becomes an exact copy.
- **At-rest encryption** (`server/core/crypto.py`): optional passphrase encryption using
  the well-reviewed `cryptography` library — PBKDF2-HMAC-SHA256 (390k rounds) key
  derivation + Fernet (AES-128-CBC + HMAC). Authenticated, so a wrong passphrase or a
  tampered file fails loudly instead of returning garbage. Unencrypted backups still work
  if the dependency is ever absent.
- **REST**: `POST /api/backup` (returns a downloadable file; `passphrase` encrypts it) and
  `POST /api/restore` (base64 body, auto-detects encryption, `replace` flag).
- **MCP tools**: `create_backup(path, passphrase)` and `restore_backup(path, passphrase,
  replace)` — write/read a local backup file. **39 MCP tools** total (+2).
- **Dashboard**: Settings → **Backup & Restore** — download an (optionally encrypted)
  backup, and restore from a file with merge/replace choice.
- Adds `cryptography>=42` to core dependencies (also exposed as the `secure` extra). New
  DB helpers `clear_all_memories` / `clear_all_sessions` back replace-mode restore.
- 22 new tests (`tests/test_backup.py`): crypto round-trip, wrong-passphrase &
  tamper rejection, merge/replace restore, decay-state preservation, API & MCP flows.

## 2.11.0

Entity layer — roadmap Phase 2. Two new deterministic, offline entities layered over
captured memory:

- **Organizations** — the people graph rolled up one level by **email domain**.
  Reuses the same metadata extraction as People (`people.extract_people`), so there's
  one place that understands connector shapes. `domain_to_org` turns `mail.acme.co.uk`
  → "Acme"; free/personal providers (gmail, outlook, …) are excluded since they aren't
  organizations. Each org carries its people, sources, memory count, and last-seen.
  - **Engine**: `list_organizations(limit)`, `get_organization(query)`.
  - **REST**: `GET /api/organizations`, `GET /api/organizations/{key}` (404 when unknown).
  - **MCP tools**: `list_organizations`, `about_organization`.
  - **Dashboard**: **Organizations** page (list + per-org detail with people & memories).
- **Decisions** — deterministic detection of decision statements in episodic content
  ("we decided", "agreed to", "we chose", "going with", "karar verdik", "üzerinde
  anlaştık", …). The containing sentence is extracted, de-duplicated, windowed by days,
  most-recent-first — "what did we decide, and when/where". No LLM.
  - **Engine**: `list_decisions(project, days, limit)`.
  - **REST**: `GET /api/decisions?days=&project=&limit=`.
  - **MCP tool**: `list_decisions`.
  - **Dashboard**: **Decisions** page with a 30d/90d/1y range switch.
- Shared `_event_date()` helper now underpins `timeline()`, `briefing()`, and
  `list_decisions()` so "when did this happen" is answered identically everywhere.
- **37 MCP tools** total (+3). 27 new tests (`tests/test_organizations.py`,
  `tests/test_decisions.py`).

## 2.10.0

Daily Briefing — roadmap Phase 3 (the killer feature): memory stops being a passive
store and becomes an active assistant. Fully deterministic and offline — no LLM key
required, so it runs anywhere and its output is reproducible.

- **Engine**: `briefing(project=None, days=7)` synthesizes a daily digest from the
  episodic layer:
  - **Today** — memories whose event date (`metadata.captured_at` else `created_at`)
    falls on today, with the parsed `HH:MM` time, sorted chronologically (untimed last).
    Surfaces today's meetings and events.
  - **Open commitments** — action items detected across the last `days` days via
    marker phrases (English + Turkish: "I'll / I will / we'll / going to / need to /
    TODO / action item / follow-up", "yapacağım / göndereceğim / halledeceğim /
    takip ed…"). The containing sentence is extracted, de-duplicated, capped at 30,
    most-recent-first.
  - **Might be forgetting** — up to 5 lowest-retention memories (reuses the fading
    computation) to review or pin.
  - **Counts** — today / commitments / fading / recent total.
- **REST**: `GET /api/briefing?days=&project=`.
- **MCP tool**: `briefing` (34 tools total) — a readable TODAY / OPEN COMMITMENTS /
  MIGHT BE FORGETTING digest, or "Nothing pressing" when clear.
- **Dashboard**: new **Briefing** page — three cards (Today, Open Commitments, Might
  Be Forgetting) with a counts header; click any item to open the memory detail drawer.
- 16 new tests (`tests/test_briefing.py`).

## 2.9.0

Timeline — roadmap Phase 2/3 crossover, a chronological view over the episodic layer:

- **Engine**: `timeline(days=30, project=None)` groups episodic memories by the day they
  actually happened — preferring `metadata.captured_at` (a calendar event's or email's
  real timestamp) over `created_at` (when it was captured into StackMemory) — and returns
  day-groups sorted most-recent-first, each with a count and up to 20 summarized items.
- **REST**: `GET /api/timeline?days=&project=`.
- **MCP tool**: `timeline` (33 tools total) — "Last N days: X memories across Y active
  days" digest.
- **Dashboard**: new **Timeline** page — a vertical day-by-day feed; click any item to
  open the full memory detail drawer.
- 8 new tests (`tests/test_timeline.py`).

## 2.8.0

People graph — roadmap Phase 2 (entity layer), MVP grounded in captured metadata:

- **People aggregation** (`server/core/people.py`): distinct people are extracted from
  the structured metadata the capture connectors already store — calendar `attendees`/
  `organizer`, email `from`/`to`/`cc`, transcript `speakers`. Identity merges on email
  (people rename), keeps the most descriptive display name, and counts each person once
  per memory. Pure functions, fully offline.
- **Engine**: `list_people()` and `get_person(query)` (resolves a name/email to a person
  + their memories, most recent first).
- **REST**: `GET /api/people`, `GET /api/people/{key}`.
- **MCP tools**: `list_people`, `about_person` (32 tools total).
- **Dashboard**: new **People** page — searchable list with per-source icons and counts;
  click a person for their memories + a one-click "Ask about X" summary via the Ask engine.
- 8 new tests (`tests/test_people.py`); 180 tests passing.
- Roadmap Phase 2 progress: person graph done; org/project/event entities + timeline next.

## 2.7.0

Transcript connector — the third work-life capture source, completing the Phase 1
capture trio (calendar = when/who, email = correspondence, transcript = what was said):

- **`transcript` connector**: parses meeting transcripts/captions `.vtt` (WebVTT,
  incl. `<v Speaker>` voice tags), `.srt` (SubRip), and `.txt` (Otter/Whisper/plain,
  `Speaker: text`) from Zoom, Google Meet, Teams, Otter, Fireflies. Zero-dependency
  parser, fully offline. Each meeting becomes ONE **summarized** episodic memory
  (`source=connector:transcript`, tags `meeting`/`transcript`) — reusing the project
  summarizer (LLM when `OPENAI_API_KEY` is set, deterministic extractive otherwise) —
  with the speaker list and transcript excerpt in metadata. `summarize=false` keeps the
  cleaned full transcript instead. `transcript_dir` imports a folder (one memory each).
- Wired into the connector registry, REST `/api/connectors/import`, the
  `import_from_app` MCP tool, and the dashboard "Import from Apps" panel.
- 10 new tests (`tests/test_transcript_connector.py`); 164 tests passing.
- Roadmap Phase 1: capture trio (calendar + email + transcript) done; live API sync
  (Gmail/Calendar OAuth) and Phase 2 (entity/knowledge graph) next.

## 2.6.0

Email connector — the second work-life capture source (roadmap Phase 1):

- **`email` connector**: parses `.mbox` (Gmail Takeout, Thunderbird, Apple Mail,
  Outlook export), a single `.eml`, or a folder of `.eml` files using the Python
  standard library (`email`/`mailbox`) — zero extra dependencies, fully offline, no
  IMAP/OAuth. Each message becomes an episodic memory (`source=connector:email`) with
  decoded sender/recipients (RFC 2047), subject, date, and a plain-text body excerpt
  (HTML stripped). Options: `past_days`, `max_messages`, `body_chars`,
  `exclude_senders` (skip no-reply/notification noise).
- Wired into the connector registry, REST `/api/connectors/import`, the
  `import_from_app` MCP tool, and the dashboard "Import from Apps" panel (mbox_path hint).
- 11 new tests (`tests/test_email_connector.py`); 162 tests passing.
- Roadmap Phase 1 progress: calendar + email capture done; meeting-transcript / docs next.

## 2.5.0

Calendar connector — the first work-life capture source (roadmap Phase 1):

- **`calendar` connector**: parses iCalendar `.ics` (local file `ics_path` or published
  `ics_url`) — the universal format Google/Outlook/Apple export. Each event becomes a
  memory with title, time, attendees, organizer, location, and notes; stored as episodic
  with `source=connector:calendar`. Zero-dependency parser (line unfolding, DATE/DATE-TIME,
  attendee CN extraction), fully offline for files, optional window filtering
  (`past_days`/`future_days`).
- Wired into the connector registry, the REST `/api/connectors/import` flow, the
  `import_from_app` MCP tool, and the dashboard's "Import from Apps" panel (with an
  `ics_path` field + hint).
- 11 new tests (`tests/test_calendar_connector.py`); 151 tests passing.
- Roadmap Phase 1 progress: calendar capture done; email/meeting-transcript/docs next.

## 2.4.0

Ask-your-life — the first "second brain" capability (see `docs/ROADMAP-digital-memory.md`):

- **`ask_memory` MCP tool + `POST /api/ask`**: ask a natural-language question and
  get a synthesized answer that cites the exact memories it drew from (with dates).
  LLM-powered when `OPENAI_API_KEY` is set, deterministic ranked-evidence fallback
  otherwise. Read-only — asking never reinforces memories.
- **Dashboard "Ask Your Memory" panel**: question box, example prompts, answer with
  clickable source citations that open the memory detail drawer; `asked` events in the
  live feed.
- 30 MCP tools total. New `server/core/answerer.py`, `engine.ask()`, 9 new tests
  (`tests/test_ask.py`); 140 tests passing.
- Added `docs/ROADMAP-digital-memory.md`: the vision + phased plan to grow StackMemory
  into a personal digital work-life memory.

## 2.3.1-unreleased

Release blocker hardening:

- Moved recall benchmark runtime code into packaged `server.core.benchmark`.
- Kept `scripts/benchmark_recall.py` as a source-tree wrapper only.
- Packaged the built dashboard static export under `server/dashboard` for wheel installs.
- Hardened frontend build by upgrading the Next.js line and eliminating reported production audit findings.
- Added security, contribution, Docker ignore, and public launch checklist files.
- Added packaging and embedder-mode regression tests.

## 2.3.0

StackMemory v2 improved local demo package.
