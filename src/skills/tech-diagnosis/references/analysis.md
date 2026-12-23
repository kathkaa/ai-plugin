# Reactive mode

## Entry point

Analysis (the `/tech-diagnosis fix …` prompt; called "Get fix" in older reports and elsewhere in this skill) — add a "Deep-dive" task and enter Reactive mode at Step 2. **Entry point**, decided once per run by the conversation, never the prompt wording: **from the report** if a `tech_findings` widget was rendered earlier and the issue was one of its cards; otherwise **direct**. Get fix and Analysis are the same flow with the same output.

## Connector check (once, before diagnosis)

Silently check for a code host (GitHub, GitLab, Bitbucket or Azure DevOps; reuse Step P0's result when the scan ran in this conversation), Claude in Chrome, and the store's storefront connector (e.g. Shopify). In the copy below, "[code host]" is the connected or known host, else GitHub. Send the copy verbatim, keeping only bullets for what's missing.

**Stage 1** — if anything is missing, send one short message, then one `AskUserQuestion` (`ask_user_input_v0` on claude.ai) with tappable buttons, and wait. The message:

> "Before I start — a couple of connections would make this more accurate:
> - **[code host]** — lets me point to the exact file and line that's broken, and draft a PR with the fix.
> - **Claude in Chrome** — lets me open your live pages in a real browser and run performance tests, which matters most on mobile."

With one bullet, open "one quick connection would make this more accurate:". Don't ask the question in prose; the buttons are the question. `AskUserQuestion`: header "Connections", question "Connect before I diagnose?" (one missing: "Connect [name] before I diagnose?"), single select, options in this order, only for what's missing:

| Missing | Options |
|---|---|
| Code host only | "Connect [code host]" · "Skip" |
| Chrome only | "Connect Claude in Chrome" · "Skip" |
| Both | "Connect [code host]" · "Connect Claude in Chrome" · "Connect both" · "Skip" |

Handle the choice: **Connect [code host]** → `suggest_connectors` (GitHub `fe983ccb-92c7-4df1-85af-b1c3340b89bb`), then wait for the connection. **Connect Claude in Chrome** → one line: "Turn on Claude in Chrome in Settings → Customize, then tell me when it's on." and wait. **Connect both** → both of the above in one reply, then wait. **Skip** → continue with no follow-up. A typed reply ("go ahead", "no thanks") counts as Skip.

**Stage 2** — only if no code host is connected after Stage 1, the platform is Shopify, and Shopify isn't available; otherwise say nothing about it. One message, then one `AskUserQuestion`, and wait:

> "Since I won't have your code repo — connecting **Shopify** lets me check your live theme and settings, so the fix is based on your real store rather than a guess."

`AskUserQuestion`: header "Shopify", question "Connect Shopify before I diagnose?", options "Connect Shopify" · "Skip". **Connect Shopify** → `suggest_connectors` UUID `80917cb7-3071-4fca-b053-a4262d356c60`, keyword `store`, then wait. **Skip** (or a typed "go ahead") → continue with no follow-up.

Tasks: Understanding the issue · Measure the impact · Trace the cause · Recommend a fix · Optional handoff.

## Step 1: Identify the signal

Translate the prompt into symptom, scope and context ("Why is LCP poor on checkout?" → Performance · LCP · checkout). Fetch immediately; ask one clarifying question only if ambiguous.

## Step 2: Fetch focused data

Targeted queries only, in parallel where possible.

- **Error detail** — `noibu_get_error` (7 days), `noibu_get_error_diagnosis` (basis for the cause), `noibu_get_issue_top_session_highlights` (`limit: 10`; its 10 most recent sessions feed the Top symptoms chips). Fetch any related issues noted at dedup; the fix then says "This fix should also resolve issue #[id] — same root cause, different trigger path."
- **Breakdown (JS and HTTP)** — `noibu_get_page_visits`, 7 days, `joinFilter.issues: [{issueId}]`, `UNIQ(SESSION_ID)` ordered descending. Run only what the output shows:
  - **Always, two queries:** by `URL` (top 5), and by `BROWSER`+`OS` together (`limit: 100`, not a top 5). Add up the second one's rows for the browser-only and OS-only totals; never query those separately.
  - **Affected total:** from the report, take it from the Automation signals query below. For an error breakdown entered direct, take the 7-day affected and domain totals from Sessions over time below. Draft PR and Create ticket run neither, so use one ungrouped query for the affected total.
  - **Error breakdown only** (direct entry, or a technical analysis asked for later): also by `COUNTRY_CODE` (top 5). A technical analysis that follows a report also fetches the 7-day domain total then, not before.
  - Never use `topBrowsers`/`topOs` counts.
- **Bot-traffic check:** a card from the final fallback scan (P1c) was never checked → treat it as direct entry for this check. Any other card from the report → don't run it; reuse the scan's result (no hit, see Bot traffic) and skip every query that only feeds it: the domain's `BROWSER`+`OS` grouping, both `BROWSER`+`OS`+`BROWSER_VERSION`+`COUNTRY_CODE` fingerprint queries (issue and domain), the zero-click measures of rule 4e, and rule 3's session lookups. If the scan's result is no longer in the conversation, treat it as direct entry for this check. Direct entry → read `bot-traffic.md` if it isn't loaded; also query by `BROWSER`+`OS`+`BROWSER_VERSION`+`COUNTRY_CODE` with `MEDIAN(PAGE_VISIT_DURATION)` (for rules 4f–4h) and the domain's `BROWSER`+`OS` grouping once per run, reusing any rule 4 query that already ran, then run the check (`bot-traffic.md`: rules 1–3 for 403/429/502/503/504, rule 4 for all) and keep the result.
- **Automation signals (only when the Analysis output will be rendered; skip for the error breakdown, Draft PR and Create ticket)** — counted with `noibu_search_sessions`, which has one row per session, so no per-session grouping is needed (`noibu_get_page_visits` rejects grouping by `SESSION_ID`). Same 7 days, `joinFilter.issues: [{issueId}]`, two calls in parallel. (1) Measures `UNIQ(SESSION_ID)` (affected) and `COUNT(SESSION_ID)` with measure filters `PAGE_VIEW_COUNT` `LESSER_THAN` 3 and `REFERRING_URL` `EQUALS` "" (short, no referrer). (2) Top-level filters `PAGE_VIEW_COUNT` < 3, `REFERRING_URL` = "" and collection `CLICKED_SELECTORS` `NOT_EMPTY`, measure `UNIQ(SESSION_ID)` (short, no referrer, but clicked). **Idle sessions** = (1)'s short-no-referrer count minus (2). Noibu doesn't record cursor position, so zero clicks stands in for an idle mouse. **Fingerprint sessions** = only when bot rules 4f–4h hit (any two): the affected sessions on the top browser + OS pair that are not on the domain's two most common versions of that browser (from the 4f query, only if the bot check ran in this analysis; when the scan already cleared rules 4f–4h, fingerprint sessions are 0 and no fingerprint query runs). Automated status never comes from browser, OS or device alone.
- **Sessions over time (error breakdown entered direct only; skip for Draft PR and Create ticket)** — `noibu_get_page_visit_trends` for the last day (`HOUR`), 7 and 30 days (`DAY`) with the issue join, plus each window's affected and domain totals.
- **Cause context** — first the code host (the stack-trace file and function, or the code that sends the failing request, ~20 lines), else the storefront (Shopify `theme_bash`, read-only `grep`/`cat`; or store data that confirms or refutes the hypothesis), else error data alone. Only connectors that belong to this store (Rules). Record what was used for "Based on".
- **Source (JS)** — code around the first merchant frame, in order: code host (~15 lines) → Chrome `fetch(<frame sourceUrl>)` sliced around line and column → `web_fetch`, sliced. If minified (single-line, mangled names, or `isMinified`), de-minify: follow `//# sourceMappingURL=` to the original file, line and function; else pretty-print ~600 characters around the column (break at `;`, `{`, `}`) and name the enclosing function. Resolved names go in code changes and technical views only.
- **Platform research** — one or two `WebSearch` queries (standard) for the error on this platform and theme (e.g. "Shopify Dawn cart/change 422"): platform docs, theme issue trackers, community threads. Note whether it's known, and any documented fix with its URL.
- **Response payloads** — never in this pass (Step 5).
- **Performance** — CWV p75 for the affected URLs/group by device and browser. Live inspection: Chrome with device emulation for the worst segment → `web_fetch https://{domain}{path}` (keep only `<script>` `src`/`crossorigin`) → pattern-based. For INP without Chrome, use Noibu clicked selectors. See `references/performance.md`.

If any enrichment source errors or is declined, treat it as unavailable and move on — no retries, no question. Then commit to one fix: the smallest change that removes the cause, who applies it (developer, merchant setting, app vendor, platform support), and rough effort. Never a try/catch or null guard that only hides the error. For errors, see `references/errors.md`.

## Step 3: Render

- **JS/HTTP, from the report** → Analysis output (below), which ends with the closing offer.
- **JS/HTTP, direct entry or technical analysis on request** → error breakdown (`error-breakdown.md`), then the closing offer.
- **Performance** → performance summary, then the closing offer.

### Analysis output (`issue_glance`)

What an Analysis from the report shows. Mostly plain text, so it streams quickly; widgets only where something must be clicked or collapsed. Exactly this order, nothing else between, and every text block sent per Keep text visible:

1. **Banner** — widget (`title: "issue_glance"`, loading `["Summing up the issue"]`).
2. **Text:** section 1, What shoppers experience.
3. **Sessions** — widget (`title: "issue_sessions"`).
4. **Text:** section 2, Why it's happening.
5. **Evidence** — widget (`title: "issue_evidence"`, loading `["Pulling the evidence"]`); skipped for a JS error with no stack trace, and then section 2 is followed directly by sections 3 and 4.
6. **Text:** sections 3 and 4 in one block.

**Section dividers.** Every numbered section (1 to 4) opens with a divider line: `---`, a blank line, then its `## [n]. [heading]`. That includes sections 1 and 2, even though a widget sits just above them, and section 4 inside the sections 3 and 4 block. Never leave a divider out because a widget already separates the sections.
7. **`next_steps`** (Step 5).

Plain language for technical and non-technical readers alike: no error codes, status numbers, endpoint or file names, or stack frames outside the Root cause line, the evidence dropdown and the code change.

**Banner.** UI kit `.tc .tc-b` card: title (16px, weight 500) with the Verified impact chip (when verified, see Verified impact) and the status chip from the report card (Active `c-bad` · Re-emerging `c-warn` · Improving `c-ok`) on its right; `.meta` `Issue #[humanId] · View in Noibu ↗` (`issueUrl`); then the signal chips row.

**Signal chips** — one row, always in this order, **at most 4 chips**, and only the chips below; no other chip types. Chips carry no time label (no "Past 7 days" suffix), but their data is still scoped to the past 7 days; a chip whose data can't be scoped to that window is replaced by its "none" form or left out rather than shown with older data. Only when the Traffic chip reads "[n]% looks automated" or "Mixed: [n]% looks automated", add one `.small` line directly under the chip row: "Looks automated means idle visits (fewer than 3 page views, no referrer and no clicks; cursor position isn't recorded, so no clicks stands in for an idle mouse) or visits from outdated browser versions with a fixed visit length." Keep only the half that produced the count. When the Traffic chip is "Real shoppers", leave this line out.

1. **Traffic** (always) — estimated split between automated and real-shopper sessions: share of this issue's 7-day sessions that are automated sessions (see below), whole number: ≥50% `ti-robot` `c-warn` "[n]% looks automated"; 10–49% `ti-robot` `c-neu` "Mixed: [n]% looks automated"; under 10% `ti-user-check` `c-ok` "Real shoppers". Uses the Step 2 automation signals.
2. **Spiking** (only if applicable) — from the 7-day daily buckets: shown only when the latest day is ≥2× the 7-day daily average, as `ti-trending-up` `c-warn` "Spiking". Otherwise omit the chip entirely.
3–4. **Top symptoms** (one chip per qualifying symptom, at most two chips) — from the Step 2 top-session highlights, take the **10 most recent affected sessions** (by session `startedAt`, newest first; if fewer than 10 come back, use those). In each session, look only at the highlight whose `errSig` equals this issue's `errSig`, and count a symptom for that session only when it's on that highlight, i.e. in the same page view as the error. A symptom on another error's highlight, or in another page view, doesn't count. A symptom **qualifies only when it appears in more than 50% of those sessions** (6 or more of 10; with fewer sessions, strictly more than half). Never use the issue's all-time `symptoms` field. Show the top two qualifying symptoms in this priority: `RAGE_CLICK` "Shoppers rage tap", `VISUAL_IMPACT` "Shoppers see it on screen", `FORM_DESERTED` "Shoppers abandon forms", `CONTACT_FOR_HELP` "Shoppers contact support", `REFRESH` "Shoppers refresh", `BACK_BUTTON` "Shoppers go back". Each chip `ti-mood-sad` `c-warn` (`c-neu` for refresh or go back). One qualifying symptom → one chip. None qualifying → a single `ti-mood-empty` `c-neu` "No shopper symptoms recorded" chip.

No trigger, drop-off, new/quiet trend, real-shopper concentration or single-page chips. Trigger and page context go in "What shoppers experience" instead. Chip text stays under ~40 characters.

**Section 1 text:**

```
## 1. What shoppers experience

- **Trying to:** [action]
- **What goes wrong:** [what they see]
- **What they do next:** [Step] → [Step] → **[Leave the site]**
- **How many:** [n] sessions in the past week, [all|mostly] on [page]
```

What they do next: 2–4 steps in session order, only steps the data shows; the last step in bold only when it's leaving. How many: never a share of all visits; when the Traffic chip is not "Real shoppers", append ", roughly [n] real shoppers".

**Sessions widget.** One row of `.act` buttons (in the UI kit): "View sessions in Noibu" (`ti-external-link`, `title="Open this issue's affected sessions in Noibu"`, `onclick="openLink('[issueUrl]')"`) and "Watch a session here" (`ti-player-play`, `title="Play the most recent affected session in this chat"`, `sendPrompt('Show a session replay for #[id] on [domain]')`). Leave out "Watch a session here" when none of the Step 2 top-session highlights has a `pageVisitVideos` entry.

**Section 2 text:**

```
## 2. Why it's happening

> Our best read of the error data, not a confirmed diagnosis.

- **What's failing:** [step that breaks]
- **Result:** [consequence for shoppers]
- **Root cause:** [1–2 lines, slightly more technical, naming the function, object, request or setting in `code`]
- **History:** [re-emerging only: marked fixed on [date] and firing again, so the earlier fix was likely partial]
- **Not affected:** [optional, a clear boundary only]
- **Less likely:** [optional, the main alternative]
- **Based on:** [plain words]
```

Built from the error itself (HTTP: path, status, `errSrc`, any approved payload; JS: message and first merchant frame, de-minified; plus `occurrenceDetails`, `insights`) sharpened by cause context. Based on uses plain words ("the failing cart update", "the response the store sent", "the theme code on GitHub", "the live theme in Shopify", "Shopify community reports"), adding "(no theme code connected for this store)" when no connector was usable. Leave out any optional line that doesn't apply.

**Evidence widget.** One `<details>`, closed by default, built from data Step 2 already fetched (no new lookups):

```css
.dd{background:var(--surface-2);border:0.5px solid var(--border);border-radius:var(--radius);overflow:hidden}
.dd summary{list-style:none;cursor:pointer;padding:9px 14px;font-size:13px;font-weight:500;color:var(--text-primary);display:flex;align-items:center;gap:8px}
.dd summary::-webkit-details-marker{display:none}
.dd summary .r{margin-left:auto;font-size:12px;font-weight:400;color:var(--text-secondary)}
.dd .code{border-radius:0;margin:0;border-top:0.5px solid var(--border)}
.hl{display:inline-block;min-width:100%;background:var(--bg-danger);color:var(--text-danger)}
.ln{color:var(--text-muted);display:inline-block;width:32px}
.foot{display:flex;align-items:center;gap:10px;padding:10px 14px;border-top:0.5px solid var(--border);font-size:12px;color:var(--text-secondary)}
```

- **JS, with this store's code** (code host, or the live Shopify theme via `theme_bash`) → summary `ti-code` "Show your code", right label "[file] · line [n]"; a `.small` label "From your theme code on [host] · [repo]" (or "From your live Shopify theme"); then about 7 numbered lines around the failing line in `.code`, the failing line in `.hl`.
- **JS, no code** → summary `ti-stack-2` "Show stack trace", right label "From Noibu" (+ " · de-minified" when resolved); the error message in `.hl`, then up to 6 frames `at [function] ([file]:[line]:[col])`, innermost first.
- **JS, no stack trace** → no widget.
- **HTTP** → summary `ti-route` "Show the failing request", right label "[METHOD] [path] · [status]"; rows Page, Trigger (from `occurrenceDetails`), Request, Response (`← [status] [reason]`, in `.hl`); query strings and fragments dropped. Then a `.foot`: response not fetched → one plain sentence on what it could confirm, plus an `.act` "Fetch response data" (`ti-file-search`, `sendPrompt('Fetch response data for #[id] on [domain]')`); fetched → "What the store sent back": status, the headers that matter and up to ~300 body characters, customer data described, never quoted. A bot-protection or automated match adds a `c-warn` line naming the signal.

**Sections 3 and 4 text:**

````
## 3. Suggested fix

**Effort:** [Quick change|Half a day|Needs a developer] · **Who applies it:** [your developer|you, in [admin location]|[vendor]|[platform] support]

- **What to change:** [the change, where, in plain words]
- **What shoppers will see:** [after the fix]
- **Known on [platform]:** [finding] · [[source] ↗](url)   (or **Not a known [platform] issue:** [why])

**Code change** ([From your theme code · `[file]` ([repo])|illustrative, likely in `[file]`]):

```diff
[≤ ~15 lines]
```

**How to test:** [one line, ending with what to expect in Noibu]

---

## 4. Who's affected · past 7 days

| | |
|---|---|
| **Browsers** | [top 3 with %] |
| **Devices** | [top 3 with %] |
````

Not a code change → replace the code change with **Setting to change:** where it lives and the exact setting or rule. A stopgap gets its own **Stopgap:** line. Devices map `iOS` → iPhone/iPad, `Mac` → Mac, `other` → Linux/other computers. When the Traffic chip is not "Real shoppers", add rows **Real shoppers** (count, top 2 browsers with %) and **Looks automated** (count, top 2 browser + OS pairs with counts).

**Automated sessions:** the larger of the idle count and the fingerprint count from the Step 2 automation signals. Never add the two: they can overlap, and per-session rows aren't available to remove the overlap. The fingerprint count applies only when two of rules 4f–4h hold. Browser, OS or device share never marks a session as automated on its own, however concentrated or unusual it is (a cluster of Edge-on-Windows buyers on corporate PCs is normal for B2B stores). Bot-traffic rules 1–4 still decide ranking in the proactive scan; they don't feed this chip.

### Performance summary

`## [Finding title]`, then: **Summary** (2–3 impact-only sentences, no codes or endpoints) · impacted-sessions widget (session count, % of total, line/area chart) · top pages table (3–5 rows) · **What's likely causing it** (opens "*From here on, I'm reasoning over the data rather than reporting it…*", 1–2 sentences starting from why) · **How to fix it** (specific code or config, test note, alternative pointer). Rank by severity → criticality → sessions; cap at 3–5 findings. Technical details on request.
