# Proactive mode

**First action — before TodoList or any query:** send "Scanning [domain] for the top technical errors and performance issues — this may take a moment."

Tasks: Scan errors · Scan performance · Rank findings and render widget · Deep-dive *(added when a finding is picked)*.

## Step P0: Code host check (silent)

Runs once per scan, after P1 and P2 have all their data and just before the report is rendered, and only decides whether each card's **Draft PR** button is enabled. Never ask, suggest a connector or mention the result here.

- **Connected** means a code host or CI/CD integration this session can push a branch to: an MCP connector for GitHub, GitLab, Bitbucket or Azure DevOps (check deferred tools too), a code host integration attached to the session, or an authenticated CLI (`gh`, `glab`) when the skill runs where it has a shell. Load deferred tools with ToolSearch to check; don't call anything that writes.
- **And** a repository for this store's theme or storefront is found with one read-only search (store name, domain or `Shopify.theme.name`), per Connectors must belong to this store. Keep the repo name for the Draft PR flow.
- Result: `codeHost = connected` only when both hold; otherwise `not connected`. A failing, declined or skipped check counts as `not connected`; no retries. Make its calls in a message of their own, never alongside `noibu_*` or other calls, so a declined prompt can't cancel them. When the user declines it, go straight on and render the report with Draft PR disabled (see Declined optional tools). The Reactive connector check reuses this result instead of checking again.

## Step P1: Scan for errors

Classification depends on the merchant, platform and telemetry paths in the platform file. Classification, Fixability check, Verified impact, Re-emerging fixed issues, No stack trace and Injected scripts are in `issue-rules.md`; Bot traffic is in `bot-traffic.md`.

**Targets:** fixable up to 3, vendor up to 2 (two separate lists). Every fixable card must pass the Fixability check (`issue-rules.md`), so fewer than 3 fixable cards is a valid result. Zero runs the final fallback scan (P1c). Wherever this file counts fixable candidates, count only those that passed its Step 1.

**Never in the report:** any issue whose `manuallyVerified` is `NO_IMPACT` (marked "no impact" by the team), and any issue whose state is `closed-ignore`. An issue whose fix status is `NOT_FIXABLE` (marked by the team) never gets a fixable card. This applies to every pass (P1a, P1b, P1c, the vendor pass) and to every fixable and vendor card. Check both fields on each search result before fetching its detail, and drop matches there; don't rely on the search filter alone. A dropped issue's slot goes to the next distinct candidate, and it never shows as a related issue either.

### P1a — Verified issues first

Search errors with `MANUALLY_VERIFIED = IMPACT` (never `LIKELY`), states new/open/in-progress/closed-fixed, `LAST_SEEN_AT` `GREATER` 48 hours ago, sorted by occurrences (see Recency in the search below). Fetch each survivor's detail, classify it and run Step 1 of the Fixability check on fixable candidates. Verified issues take the first slots in their list (badge: see Verified impact below). If verified issues already give 2 or more fixable candidates, skip P1b; otherwise always run it, excluding verified IDs.

### P1b — Fallback scan

Error search (not the priority list), last 7 days, sorted by occurrences, 30 per page, states new/open/in-progress/closed-fixed (see Re-emerging fixed issues), `LAST_SEEN_AT` `GREATER` the start of yesterday. **Exclude:** generic `HTTP Error` signatures (drop from each page if the search can't), `INSIGHTS` HTTP_ZERO and SCRIPT_ERROR, `manuallyVerified` = `NO_IMPACT`, and state `closed-ignore` (see Never in the report). HTTP errors with a specific request URL stay. **Fetch up to 3 pages**, processing each before the next; stop early once there are ≥2 fixable candidates (verified included). Vendor slots fill from whatever pages were read; never fetch another page just to find vendor issues.

**Recency in the search:** pass `LAST_SEEN_AT` as an ISO 8601 UTC timestamp, so stale errors never use up a page. If the search rejects the filter, run it without and drop stale results by their `lastSeenAt` before any other call.

**Triage each page in this order.** Each step runs only on what the previous one kept, so no call is spent on an error that's about to be discarded.

1. **From the search result alone, no calls.** Drop `NO_IMPACT` and `closed-ignore`. For `errType` `http`, the `errSig` is the status, then the request host and path (`504-store.com/cart/add`): classify it now with the HTTP rule below and drop platform and telemetry. For `errType` `js`, drop only messages naming a known injected global (see Injected scripts); everything else needs its frames. Anything the result can't settle stays in until step 3.
2. **Counts,** for what's left: 7-day occurrences and 7-day affected sessions, in parallel. Drop anything under **10 affected sessions** in 7 days (occurrences don't count toward this floor).
3. **Full detail,** for what's left: fetch it, then classify JS errors by their frames and confirm the HTTP classification against the request URL. Then run Step 1 of the Fixability check on every fixable candidate.
4. **Click and symptoms,** for fixable candidates only: click-caused = `INSIGHTS` contains `ALL_USERS_CLICKED`; symptoms = rage clicks, broken button, on-screen error or `LOST_SESSIONS` in the search result or detail. Call `noibu_get_issue_top_session_highlights` for symptoms only to break a tie that those fields leave open. Click-caused ranks above non-click; symptoms break ties.

**7-day occurrences:** never from the error detail's browser/URL counts. Batch the page's UUIDs into `noibu_get_error_trends` (`timePeriod: ONE_WEEK`, `currentInterval: CURRENT`, `steps: [0,1,2,3,4]`); sum the 7 most recent daily buckets. This number is used for the score and the card. It is never used for the volume floor, because one looping session can fire an error dozens of times.

**7-day affected sessions:** one `noibu_get_page_visits` call per candidate over the last 7 days with `joinFilter.issues: [{issueId}]`, no grouping, measure `UNIQ(SESSION_ID)`. Batch these calls in parallel. This number is the volume floor. Reuse it in Bot traffic rule 4b rather than querying again.

**Classification by type:**

- **JS** — any merchant frame → fixable candidate, then the Fixability check and Bot traffic rule 4; only vendor frames, or vendor and platform frames → vendor; only platform/telemetry frames → skip; only browser-injected frames → skip (see Injected scripts); only browser-extension frames (`chrome-extension://`, `moz-extension://`, `safari-web-extension://`) → skip; no frames, or only `[native code]` / `<anonymous>` frames → skip (see No stack trace).
- **HTTP** — by request host: relative or the store's own domain (with or without `www.`, any subdomain) → **fixable candidate**, then the Fixability check, unless the path is one the platform file lists as a platform beacon or loader served on the store domain (Shopify `/api/collect`, `/.well-known/shopify/monorail/`, `/cdn/wpm/`, `/cdn/shopifycloud/`) → skip as telemetry; telemetry host → skip; platform host that isn't the store's domain (e.g. `cdn.shopify.com`, `cdn11.bigcommerce.com`) → skip; any other host → vendor. Then Bot traffic (rules 1–3 for 403/429/502/503/504, rule 4 for every status).

**Deduplicate:** same primary file (or request URL) and same message/type → keep the higher-ranked, note the other as a related issue; the freed slot goes to the next distinct error.

**Vendor pass** (in parallel): same search, filters and classification; vendor candidates form their own pool, ranked by score only (click-caused not required).

### P1c — Final fallback scan

Runs only when P1a and P1b, after every filter and replacement, leave **zero fixable cards**. Vendor and performance findings don't count, so it runs even when those exist. It is deliberately simple: **fixable + most occurrences**, so the section isn't empty while the store has any fixable error.

1. **Search:** error search, `days: LAST7_DAYS`, sorted by `OCCURRENCES` descending, 30 per page, states new/open/in-progress/closed-fixed, no `LAST_SEEN_AT` filter. Reuse pages and details already fetched. Apply the same signature exclusions as P1b (generic `HTTP Error`, HTTP_ZERO, SCRIPT_ERROR) and Never in the report.
2. **Fixable:** classify each result and run **Step 1 of the Fixability check only**, in occurrence order. Skip Steps 2 and 3.
3. **Pick:** deduplicate, then take the first 3 that pass, by occurrences in the window. No score weight.
4. **Keep going until there's a result:** read further pages until 3 pass or 5 pages are read. Still zero → keep reading until one passes or the results run out, then repeat with `LAST30_DAYS`, then `LAST90_DAYS`. Stop at the first window that gives at least one.

**Filters that don't apply here:** the 10-session floor, recency, Bot traffic, No visible harm, Expected shopper errors, After-purchase errors, click-caused ranking. Don't make extra calls to check them. If a pick was already dropped by one of them earlier in this run, it can still be shown, but its description says why in plain words (e.g. "Much of this traffic looks automated", "This happens after the order is placed").

**On the report:** render these as normal cards, with no label or note that they came from a fallback scan. Occurrences and their label use the window that gave the result ("past 30 days"), with counts from `noibu_get_error_trends` for the matching `timePeriod` (`ONE_WEEK`, `ONE_MONTH`, `THREE_MONTHS`). An issue not seen since the start of yesterday gets no Active chip; its last seen date shows that. Only when all three windows have no fixable error does the section show its empty state.

### No visible harm

Runs with rules 4e–4h (`bot-traffic.md`), on the provisional fixable picks only, and never on a verified or click-caused issue. One `noibu_search_sessions` call over the same 7 days with `joinFilter.issues: [{issueId}]`, measures `UNIQ(SESSION_ID)` and predefined `CONVERSION_RATE`; once per run, the same for the domain filtered to the candidate's top browser + OS pair (from rule b). Drop the pick when its affected sessions convert **at or above** that pair's rate **and** no shopper symptom qualifies under the Top symptoms rule (more than half of the 10 most recent affected sessions, on the error's own highlight). Never use a better conversion rate as proof of harm or of no harm on its own: engaged shoppers see more pages and so meet more errors, which pushes the affected rate up.

### Failed-to-fetch errors

Title starts "Failed to fetch" or source `FetchException`. Ranked normally only when `occurrenceDetails` says **"always when users clicked on …"**; otherwise it fails the Fixability check as a fixable candidate, and as a vendor candidate it is de-prioritized below every normally ranked one (still subject to every filter).

### Expected shopper errors

A store is supposed to reject an invalid coupon or a declined card, so that rejection isn't a bug. An HTTP error is **expected** when its status is 400 and its request path has a segment for shopper-entered checkout input: `coupon(s)`, `payment(s)`, `promo`, `discount(s)`, `gift-card(s)` or `giftcertificate(s)`, on the store's domain or a payment provider's. A 400 whose `insights` contain `invalid_coupon` is expected whatever its path. Applies to fixable and vendor candidates, click-caused or not.

- **Handling:** rank it below every other candidate, including failed-to-fetch, and leave it out of the report by default. Never use one to fill a slot; show fewer cards instead.
- **Exceptions, which rank normally:** the issue is verified (`manuallyVerified` = `IMPACT`), or it is spiking: the latest full day has at least 10 occurrences and at least 3× the average of the other full days in the window. A spike can mean valid coupons or cards are being rejected; say that in the card description.
- Other statuses on these paths (401, 403, 404, 409, 429, 5xx) are never expected errors and rank normally.

### After-purchase errors

An error on the order confirmation page can't cost the order, because the shopper has already paid. For every candidate with occurrences on such a page, run one `noibu_get_page_visits` call over the same 7 days with `joinFilter.issues: [{issueId}]`, grouped by `URL`, measure `UNIQ(SESSION_ID)`. Confirmation pages are paths containing `order-confirmation`, `order-received`, `thank-you`, `thank_you` or `checkout/success`.

- **≥75% of affected sessions on confirmation pages** → drop the candidate, click-caused or not and whatever its symptoms, unless it is verified. The freed slot goes to the next distinct candidate. Never pad with one.
- **Under 75%** → keep it, and score it by the page that isn't a confirmation page.
- Confirmation pages never count as Checkout for the score weight or page criticality; they count as Other.

Both rules apply to the proactive report only, and not to P1c. An Analysis entered direct still diagnoses the issue, and says plainly when the error is expected or happens after purchase.

### Score and selection

**Score** = 7-day occurrences × weight (Checkout 5, Cart 4, PDP 3, Collection 2, Home 1, Other 0.5).

- **Fixable (up to 3):** verified (by occurrences) → click-caused → non-click (by score). Only candidates that passed Step 1 of the Fixability check are ranked.
- **Vendor (≤2):** verified → by score → de-prioritized failed-to-fetch.

Candidates flagged by rules 1–4d and 4i are already gone at this point; rules 4e–4h, No visible harm, and Steps 2–3 of the Fixability check (fixable picks) now run on the provisional picks only, and any pick they flag or fail is replaced by the next-ranked candidate.

Never pad with errors that failed a filter or the Fixability check, expected shopper errors or after-purchase errors, even if that leaves fewer than 2 fixable cards. The one exception is P1c, which runs at zero fixable cards and sets its own filters. Zero vendor issues shows the empty state. **Capture per card:** `humanId`, error message (`title`, or `jsError.message` if truncated; ~140 chars max), `issueUrl` exactly as returned, 7-day occurrences. HTTP errors also capture the **request URL** (`info.pvEventErr.url` from the fetched detail; if absent, rebuild it from `errSig` after the status prefix). Show the request as a path for first-party hosts (`/cart/add`) and as host + path for any other host (`us.i.posthog.com/s/`); always drop the query string and fragment, since they can carry tokens or customer data. Keep any `*` wildcards from a rebuilt URL as they are.

## Step P2: Scan for performance

CWV p75 (LCP, INP, CLS) across page groups, last 30 days; keep pages with any metric outside Good (`references/performance.md`). **Score** = traffic weight (highest = 1.0) × severity (Poor 3, Needs improvement 1, per metric). Take the top 2; capture page/group, worst metric, p75, band, traffic and device (Mobile or Desktop).

**Ignored performance insights.** Before ranking, read the domain's business context once (`noibu_get_business_context`) and its `## Ignored performance insights` section, if any (one line each: `- [metric] · [page group] · [device] · band [band] · ignored [date]`). Drop a finding whose metric, page group and device match a line, and give its slot to the next-ranked finding, unless its band is now **worse** than the band on that line (Needs improvement → Poor). A worse one stays in the report, and its description ends with "You hid this on [date]; it has gotten worse since." No business context, no section, or a failed read → nothing is dropped. Never mention the list in the report otherwise.

## Step P3: Render the report

Rank all findings by score × criticality (ties by criticality); P1c cards stay in occurrence order. `show_widget` with `title: "tech_findings"`, loading `["Scanning for errors...", "Checking performance...", "Ranking findings..."]`. If cards aren't available on this turn (see Cards in `SKILL.md`), give the findings as text grouped as in the widget, with each card's issue number, error message, View in Noibu link and prompt written out, and ask which to start with in one plain chat question.

**Card actions** (fixable and performance cards; vendor cards keep "Share with vendor" and "Ignore"). One row of four small buttons, in this order, each with a Tabler icon and a `title` tooltip that says what it does in plain words:

| Button | Icon | Tooltip | Prompt (issue card · performance card) |
|---|---|---|---|
| Draft PR | `ti-git-pull-request` | Connected: "Draft a code change for your developer to review". Not connected: "Connect GitHub, GitLab, Bitbucket or Azure DevOps for this store to draft a pull request" | `/tech-diagnosis draft pr #[id] on [domain]` · `/tech-diagnosis draft pr [LCP\|INP\|CLS] on [page-url] for [domain]` |
| Create ticket | `ti-ticket` | "Send this to your dev team in Linear, Jira, GitHub Issues or Notion" | `/tech-diagnosis ticket #[id] on [domain]` · `/tech-diagnosis ticket [LCP\|INP\|CLS] on [page-url] for [domain]` |
| Analysis | `ti-zoom-scan` | "See the cause and the recommended fix" | `/tech-diagnosis fix #[id] on [domain]` · `/tech-diagnosis fix [LCP\|INP\|CLS] on [page-url] for [domain]` |
| Ignore | `ti-eye-off` | Issue: "Hide this issue from future reports". Performance: "Hide this insight from future reports unless it gets worse" | `Ignore issue #[id] on [domain]` · `Ignore performance insight [LCP\|INP\|CLS] on [page group] ([Mobile\|Desktop]) for [domain]` |

Draft PR gets the `disabled` attribute when Step P0 found `codeHost = not connected`; it is never hidden. The `.acts` and `.act` classes are in the UI kit.

**Badges:** Active `c-bad` · Re-emerging `c-warn` (always for a re-emerging `closed-fixed` issue) · Improving `c-ok`, plus Verified impact `c-pro` beside the status badge only when the issue is verified (see Verified impact). Every issue card shows the issue number, the verbatim error message, a View in Noibu link and 7-day occurrences, under a plain-English title and description. HTTP cards (fixable and vendor) append the failing request to the error message on one line — `[Error message] at [request]`, e.g. `422 Unprocessable Entity at /cart/add` — so a developer can tell which endpoint broke without opening Noibu; JS cards show the error message alone.

**Benchmark bar** (performance): green/yellow/red flex and scale per metric — LCP 25/15/60 over 0–10s ("2.5s", "4.0s"); INP 20/30/50 over 0–1000ms ("200ms", "500ms"); CLS 10/15/25 over 0–0.5 ("0.1", "0.25"). Marker at value ÷ scale max × 100%, capped at 95%.

```html
[UI kit style]
<h2 style="position:absolute;width:1px;height:1px;overflow:hidden">Tech findings for [domain] — issues: last 7 days · performance: last 30 days</h2>
<div style="display:flex;flex-direction:column;gap:24px;padding:4px">
 <div><p class="cap">Issues you can fix</p>
  [Per fixable error, up to 3:]
  <div class="tc" style="margin-bottom:10px">
   <div class="tc-h"><span class="cap" style="margin:0">[Error type]</span><span>[Only if manuallyVerified = IMPACT: <span class="chip c-pro" title="Confirmed by your team to affect conversion"><i class="ti ti-rosette-discount-check" aria-hidden="true"></i>Verified impact</span> ]<span class="chip [c-bad|c-warn|c-ok]">[Active|Re-emerging|Improving]</span></span></div>
   <div class="tc-b"><p class="ttl">[Plain-English title]</p><p class="txt">[1–2 sentences: what's wrong, where, who]</p>
    <p class="meta">Issue #[humanId] · <a href="[issueUrl]" style="color:inherit">View in Noibu ↗</a></p><p class="mono">[Error message][HTTP only: " at [request path or host + path, no query string]"]</p>
    <p class="meta" style="font-size:13px;margin-bottom:16px">[n] occurrences in the past [7 days, or the P1c window] · last seen [date][closed-fixed only: " · marked fixed [date]"] · [pages]</p>
    <div class="acts"><button class="act" title="[Draft PR tooltip]" [disabled when codeHost = not connected] onclick="sendPrompt('/tech-diagnosis draft pr #[id] on [domain]')"><i class="ti ti-git-pull-request" aria-hidden="true"></i>Draft PR</button><button class="act" title="Send this to your dev team in Linear, Jira, GitHub Issues or Notion" onclick="sendPrompt('/tech-diagnosis ticket #[id] on [domain]')"><i class="ti ti-ticket" aria-hidden="true"></i>Create ticket</button><button class="act" title="See the cause and the recommended fix" onclick="sendPrompt('/tech-diagnosis fix #[id] on [domain]')"><i class="ti ti-zoom-scan" aria-hidden="true"></i>Analysis</button><button class="act" title="Hide this issue from future reports" onclick="sendPrompt('Ignore issue #[id] on [domain]')"><i class="ti ti-eye-off" aria-hidden="true"></i>Ignore</button></div></div></div>
  [None: <div class="tc tc-b"><p class="txt" style="margin:0">No active errors found that you can fix directly.</p></div>]
 </div>
 <div><p class="cap">Performance</p>
  [Per finding, up to 2: same card shell, header [LCP|INP|CLS] + status chip; body: title, 1–2 sentences (what's slow, where, how bad), benchmark bar:]
  <div style="display:flex;align-items:center;gap:12px;margin-bottom:4px"><span style="font-size:20px;font-weight:500;min-width:48px">[p75]</span>
   <div style="flex:1;position:relative;height:24px"><div style="display:flex;height:100%;border-radius:5px;overflow:hidden;gap:1px;font-size:10px;text-align:center;line-height:24px">
    <div style="flex:[g];background:#D1FAE5;color:#065F46">✓</div><div style="flex:[y];background:#FEF3C7;color:#92400E">!</div><div style="flex:[r];background:#FEE2E2;color:#991B1B">✕</div></div>
    <div style="position:absolute;top:-3px;left:[marker]%;transform:translateX(-50%);width:2.5px;height:30px;background:var(--text-primary);border-radius:2px"></div></div></div>
  <div style="display:flex;padding-left:60px;margin-bottom:16px"><div style="flex:[g]"></div><span class="small" style="font-size:10px;transform:translateX(-50%)">[t1]</span><div style="flex:[y]"></div><span class="small" style="font-size:10px;transform:translateX(-50%)">[t2]</span><div style="flex:[r]"></div></div>
  [then: <p class="meta" style="margin-bottom:16px">[traffic · page group]</p> and the `.acts` row as on issue cards, with the performance prompts and tooltips from Card actions. Device stays captured for ranking and Ignore, but isn't shown on the card]
  [None: "No significant performance issues found."]
 </div>
 [If vendor errors exist:]<div><p class="cap">Vendor issues</p>
  [Per vendor error, up to 2: <details class="tc"> with a <summary class="tc-h" style="cursor:pointer;list-style:none"> showing "[Vendor] — [Error type]" and a <span class="details-toggle small">Show details</span> label; body as a fixable card (HTTP vendor errors keep the "at [request]" suffix), meta "[n] occurrences in the past 7 days · [vendor] · [pages]", buttons "Share with vendor ↗" (sendPrompt('/tech-diagnosis share with vendor #[id] on [domain]')) and "Ignore"]
  [None: "No third-party app errors detected."]
 </div>
 <div class="sec"><button class="btn" style="background:var(--fill-primary);color:var(--on-primary);border-color:var(--fill-primary)" onclick="sendPrompt('Schedule recurring tech scan for [domain]')">Set up automations ↗</button></div>
</div>
<script>document.querySelectorAll('details').forEach(function(d){d.addEventListener('toggle',function(){var l=d.querySelector('.details-toggle');if(l)l.textContent=d.open?'Hide details':'Show details'})})</script>
```
