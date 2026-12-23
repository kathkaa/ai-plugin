# Issue rules

Shared by the scan and the analysis.

### Classification

Mechanical, no judgment calls. This sorts issues by origin; it doesn't prove one can be fixed. **Fixable candidate:** a merchant-code frame (not a browser-injected one, see Injected scripts), or a first-party request URL that isn't a platform beacon path from the platform file. In the proactive scan it must also pass the Fixability check below. **Platform:** only core-platform frames, a platform host that isn't the store's domain, or a network failure (status 0, ERR_NETWORK, aborted) with no stack. **Telemetry:** analytics/pixel/beacon scripts from the platform file. **Vendor:** other third-party frames or hosts, including `*.shopifyapps.com`, Shop app, Shop Pay. Discard platform and telemetry.

### Fixability check

First-party isn't the same as fixable. In the proactive scan, a fixable candidate gets a card under "Issues you can fix" only when the store's own team (developer, agency or admin) can remove the cause by changing something they control: theme or custom code, content, a store setting, or a server they run. **No exceptions**, including verified, click-caused and re-emerging issues. When the evidence doesn't settle it, the candidate fails.

**Step 1: every fixable candidate, from the detail already fetched.** First matching row wins:

| Candidate | Result |
|---|---|
| JS, no usable frames (missing, `[native code]`, `<anonymous>`) | Fail: nothing to point a developer at |
| JS, browser noise: `ResizeObserver loop`, or an `AbortError` / aborted request from the shopper leaving the page | Fail |
| JS, "Failed to fetch" type, not "always when users clicked on …" | Fail: usually the shopper's connection |
| JS, the innermost usable frame (ignoring monitoring wrappers such as Sentry or rrweb) is merchant code | Pass |
| JS, the innermost usable frame is vendor or platform code, with a merchant frame further out | Pass only when the message or frames show the merchant call is at fault (wrong argument, missing element, called before load). Otherwise vendor frame → vendor list, platform frame → fail |
| HTTP, sent by a vendor script, or to an app's path on the store domain (Shopify app proxies: `/apps/`, `/a/`, `/community/`, `/tools/`) | Vendor list |
| HTTP 403 or 429, or any `/cdn-cgi/` path | Pass only when a merchant frame or the captured response shows the store's own code or a setting the store controls causes it. Otherwise fail |
| HTTP 500, any platform | Pass |
| Any other HTTP 5xx (501, 502, 503, 504, 52x …), any platform | Fail |
| HTTP 408 | Pass only on a server the store runs (Magento, WooCommerce, custom backend). Otherwise fail |
| HTTP 404 or 410 for something the store owns (page, product, image, theme file) | Pass |
| Other HTTP 4xx | Pass when a merchant frame sent it, or `occurrenceDetails` ties it to a click on the store's own interface. Fail when the response or `insights` show a correct rejection (sold out, quantity limit, invalid input), or the sender is unknown |

**Step 2: provisional picks only.** Call `noibu_get_error_diagnosis` once per pick, in parallel. A diagnosis that puts the cause in a third-party app sends the pick to the vendor list; one that puts it in the platform, browser, extension or shopper's network fails it, except an HTTP 500, which only a third-party app cause can move. A missing or inconclusive diagnosis leaves the Step 1 result in place.

**Step 3: name the fix.** For each remaining pick, state internally what would be changed, where (file, function, page, setting or endpoint) and by whom. If that can't be stated from the evidence, or the only change would be hiding the error (try/catch, null guard), it fails. For an HTTP 500, naming the failing endpoint and the page or action that calls it is enough. Never put this on the card.

A failed candidate is left out of the report entirely and its slot goes to the next-ranked candidate. A candidate sent to the vendor list competes there under the vendor rules. Never pad: one card is a correct result, and zero runs the final fallback scan (P1c in `scan.md`), which uses Step 1 only. An Analysis entered direct skips this check and still diagnoses the issue, saying plainly when the store can't fix it.

### Verified impact

An issue is **verified** when its `manuallyVerified` field is exactly `IMPACT`, meaning someone on the team confirmed it hurts conversion. Read that field for every card, whichever pass found the issue (P1a, P1b, the vendor pass, or a Get fix entry); it comes back on both the search result and the error detail. `LIKELY` (an AI prediction), `UNLIKELY`, `NO_IMPACT`, `UNKNOWN` or null never count as verified and get no badge. Every verified card, fixable or vendor, shows the **Verified impact** chip (`ti-rosette-discount-check`, `c-pro`) with `title="Confirmed by your team to affect conversion"`, placed left of the status chip. Unverified cards show no chip.

### Re-emerging fixed issues

A `closed-fixed` issue joins every pass (P1a, P1b, the vendor pass) only when it has occurrences in today's or yesterday's bucket. It goes through the same filters, classification, bot check and ranking as an open issue. Its status chip is always **Re-emerging** (`c-warn`), and its meta line adds "marked fixed [closedFixedAt date]" after last seen. If the issue's description says the fix covered only some pages, mention in the card description that it's still firing elsewhere. In a Get fix, say in "Why it's likely happening" that it was marked fixed on [date] and is firing again, and treat the earlier fix as partial.

### No stack trace

A JS error whose only frames are missing, `[native code]` or `<anonymous>` never appears in the proactive report, because there is no code to point a developer at (see Fixability check). It can still be analysed when the user enters it direct: skip the source lookup; trace the cause from `occurrenceDetails` (the trigger), pages, browser and OS, and platform research. Say "no stack trace, so the source file is inferred" in Based on, and label any code change "Illustrative".

### Injected scripts

Browsers and in-app webviews (Facebook, Instagram, TikTok, Google app) inject scripts into the page, and their errors report the page's own URL as the source, so they look like inline theme code. A JS frame whose `sourceUrl` is a page URL (no script file), typically `global code` or `<anonymous>` at line 1, counts as merchant code only when the failing identifier appears in that page's own source: one `web_fetch` of the frame's URL (query string dropped), or a theme search when a code host or storefront connector is available. Not found → injected → skip. Messages naming a known injected global skip without fetching: `_AutofillCallbackHandler`, `__gCrWeb`, `webkit.messageHandlers`, `WeixinJSBridge`, `instantSearchSDKJSBridgeClearHighlight`, `ztePageScrollModule`. A failed fetch keeps the candidate.
