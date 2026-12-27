# LEDGER — what the agent learned, newest first

Seeded Dec 25, 2026 from the real campaign record (Sept–Dec 2026). Backfill is honest: real incidents, real numbers, artifacts named.

---

### 1. Packaging failures dress up as capability failures
- **When:** Nov 17, 2026 — PLE run5
- **Incident:** run5 scored 0.000. Postmortem showed the agent had fully populated the workbook (Diaphragm 217, Chords 121, Drift 25 rows) — but zipped it with a stale nested `filesystem/` copy whose sheets were empty. The verifier read that one. The capability was there; the packaging lied.
- **Rule:** when a run scores zero, check the *contract boundary* (what got shipped, not what got built) before touching the logic.
- **Artifact:** audit v3 — duplicate-member + nested-filesystem detection; `~/projects/my-harness/` (eval scripts), LEDGER in PLAN.md.
- **Scope:** agent-eval pipelines; generalize cautiously to any "it works on my machine" failure.

### 2. A score without a controlled comparison is noise wearing a suit
- **When:** Dec 18, 2026 — run8a/8b
- **Incident:** gemini-2.5-flash was discontinued mid-campaign (OpenRouter 404). Prior scores (0.011–0.022) were on a dead model; comparing them to 3.5-flash numbers would have produced a fake "improvement" or fake regression. Clean ablation = same model, same task, one lever flipped.
- **Rule:** never compare scores across a changed variable you didn't choose. Re-baseline after any model/config change.
- **Artifact:** run8a/8b pair (0.0365 vs 0.0921, +152% — the campaign's cleanest result), PLAN.md ledger.
- **Scope:** benchmark work; don't over-extend to single-sample real-world ops.

### 3. Levers that help a failing baseline can be neutral on a passing one
- **When:** Dec 24, 2026 — run9a/9b
- **Incident:** the two levers (audit+repair, content round) bought +152% on task one (baseline failed). On task two the baseline already passed (0.5435) and the levers scored 0.5217 (−2.2pts, within noise). Published the neutral result with a scope condition instead of burying it.
- **Rule:** characterize before you generalize — a lever is a claim with a domain, not a fact.
- **Artifact:** run9a/9b, writeup.md + Kaggle submission (re-submitted Dec 24).
- **Scope:** eval ablations; also the honest-marketing stance in general.

### 4. Browser background throttling silently kills API calls
- **When:** Dec 22, 2026 — Apple Music library export
- **Incident:** the MusicKit API export kept dying mid-run — not auth, not rate limits. Edge throttled backgrounded/lost-focus windows, killing in-flight fetches. 14,615 songs exported only after disabling throttling via launch flags.
- **Rule:** when long page-driven automation dies at random intervals, suspect *focus-state throttling* before auth/network; drive the browser in a foreground-disabled-throttle window.
- **Artifact:** skill `drive-user-edge-cdp` (launch flags + full procedure).
- **Scope:** Chromium/Edge automation; Safari untested.

### 5. The bug is sometimes downstream of the symptom
- **When:** Dec 23, 2026 — music playback retest on Hermes 1.1.x
- **Incident:** tool calls returned `phone_unavailable (no_channel)` twice — yet wrong music played anyway. The channel error was real but not the whole story: some fallback path fired. Treating the logged error as THE bug would have "fixed" the wrong thing.
- **Rule:** when an error fires but the behavior changes anyway, a second path executed. Find the path before patching the error.
- **Artifact:** debugging-discipline skill (§19: disconfirming evidence outranks diagnosis); vendor bug filed separately.
- **Scope:** multi-path systems — plugins, fallbacks, retries.

### 6. Element screenshots lie; pixels don't
- **When:** Dec 24, 2026 — site console mobile fix
- **Incident:** element screenshot showed an overlap fixed; live render still had the concierge button colliding. Playwright scrolls elements to the viewport bottom where fixed widgets live, producing flattering geometry. Numeric measurement (711 < 728) caught it.
- **Rule:** verify layout with computed geometry, never element screenshots.
- **Artifact:** skill `personal-brand-site` (site-qa rules).
- **Scope:** fixed-position UI + any viewport-dependent layout.

### 7. "Invalid format" errors often mean aspect, not bytes
- **When:** Dec 24, 2026 — Kaggle writeup figures
- **Incident:** "images too wide" was actually the thumbnail cropper wanting squarer aspect (1520×560 → 900×900 squares fixed it). "Same pic every time" was pixel-distinct files with visually identical all-dark thumbnails. Two rejections, two different real causes.
- **Rule:** when a validator rejects, reproduce its *actual check* locally before resizing anything.
- **Artifact:** labeled square figures (FIG 1/2/3, 900×900) in `ple-submission/`.
- **Scope:** upload validators of all kinds.

### 8. A single-file patch followed by a directory sync is a data-loss bug you give yourself
- **When:** Dec 24–25, 2026 — hire page console CSS
- **Incident:** console CSS rules were applied to `hire/index.html` only, then `cp hire.html hire/index.html` (the flat-file/directory sync step) overwrote them. Page shipped without the rules; caught by computed-style verification.
- **Rule:** every edit must land in ALL copies in the same pass, or the sync runs first. Verify the *served* bytes, not the intent.
- **Artifact:** hire page fix `fe8fa7c`; site skill sync rule.
- **Scope:** any flat-file + directory-copy deploy pattern.

### 9. Cache versioning is part of the feature, not cleanup
- **When:** Dec 2026, repeatedly — enhance.css deploys
- **Incident:** stale CDN/browser copies of CSS made shipped changes invisible until `?v=` was bumped on every referencing page.
- **Rule:** asset change = version bump across all referencers in the same commit.
- **Artifact:** site tokens (`v=20261224b` convention).
- **Scope:** any cached asset behind a CDN.

### 10. In "best X" bounties, the cut is depth, not cleverness
- **When:** Dec 25–26, 2026 — make.fun "best open world game" ($175, 50 paid places)
- **Incident:** EMBERWILDS — an original open-world game built from a one-line prompt in one evening (~3,800 lines, 22 modules, touch port, zero console errors), submitted with a transcript-gated proof chain that passed every integrity check at 99.8% authored. Round 3 of 4: score 313,518, rank #1922 of 6,876 — top 28%. The final judges took only the top 200 by dev rating. We weren't close. The judging bought world *content*: weeks of biome/quest/loop depth, not one overnight push, no matter how clean the build or the receipts.
- **Rule:** match the budget to the metric. Originality and integrity pass the gate; only depth wins the cut. For judged "best X" competitions, plan polish rounds across days — an overnight build is a demo, not a contender.
- **Artifact:** game live at `landenjackson.github.io/emberwilds` (repo `landenjackson/emberwilds`, commit `efb70c0`), submission `01a2afab-799b-7713-8e28-cd55f5d0e707`, skill `makefun-bounties` (validated bundle/submit flow).
- **Scope:** judged competitions of any kind; also scoping client work sold as "fast".

### 11. Completeness is a product feature — cherry-picking reads as broken
- **When:** Dec 27, 2026 — DocSearch (document-search bot) first user test
- **Incident:** the doc-search bot answered from top-ranked passages. The user's document was a Qualtrics "master file" — survey scaffolding won keyword matches, statistics lines (4 words) were filtered out by a ≥6-word heuristic, the report repeated itself 3×, and the summary LLM only ever saw the top 5 of 66 chunks. Six rounds of "still incomplete." Every individual fix was correct; the pattern was the product answering with a *sample* of the document instead of the *document*.
- **Rule:** users judge completeness, not effort. Anything user-facing that samples (retrieval, summaries, filters) must be verified programmatically against the full set — every entity present, no silent gaps — before it ships. Never eyeball a sample and call it complete.
- **Artifact:** `~/projects/nemo-spike/docbot/` — whole-document synthesis (entire index in document order, ~$0.0003/summary), duplicate-chunk collapse, stat-line preservation, multi-message delivery; skill `local-doc-rag`.
- **Scope:** any RAG/retrieval product, summaries, dashboards, "top N" anything.
