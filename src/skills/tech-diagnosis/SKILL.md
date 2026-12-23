---
name: "tech-diagnosis"
description: "Diagnose technical issues and Core Web Vital performance problems using Noibu data, and recommend a fix. Use when you want to know what's broken across the store, why an error is happening, what's causing errors, the root cause of poor page performance, how to fix a technical issue, why an error rate spiked, or where errors are concentrated."
---

# Tech Diagnosis

- **Proactive** — no specific issue. Scans for the highest-value errors and CWV problems and renders a prioritized report.
- **Reactive** — a specific signal is named. Produces a self-contained finding: summary, cause and fix.

**Only load what the flow needs.** This file holds the shared rules. Read the reference files listed for the flow in the routing table, in one batch, before its first query, and no others. Skip a file whose full text is already in the conversation.

**Call metadata:** on every `noibu_*` call this skill drives, pass `skill: "tech-diagnosis"` and a short `skillStep` (see the `querying-noibu-data` skill).

## Noibu connection check

Runs before anything else in this skill.

- **Check:** Noibu is connected when a tool ending in `noibu_get_domain` is available (load it with ToolSearch if tools are deferred) and the first `noibu_*` call doesn't fail on authentication. Connected → continue with the skill silently.
- **Not connected, user present:** stop the skill and reply with:
  - **A message, every time** (including later questions in the same chat), before the question. Two or three sentences: restate the user's question, say what you'll do once connected (time windows, comparisons, what they'll get back, from this skill's workflow), and end with "First, Noibu needs to be connected." No numbers or guesses about their store. With no question, describe what the skill does by default. This overrides "work quietly" and "no narration" rules, which apply only once connected.
  - **Then one `AskUserQuestion`:** header "Noibu"; question "To <what they asked, in a few words>, Noibu needs to be connected. Do you have a Noibu account?" (under 120 characters); options "I have an account" ("Sign in to Noibu to connect it, then I'll continue") and "Start a free trial" ("Create a Noibu account at noibu.com/free-trial-claude").
  - Never send the user to Settings or mention other connectors or Noibu servers (local, staging, test).
- **"I have an account":**
  - Desktop, Cowork or claude.ai (`suggest_connectors` available): call `search_mcp_registry(["noibu"])`, keep only the result whose `url` is exactly `https://mcp.noibu.com/mcp`, and call `suggest_connectors` once with only its `directoryUuid` and `keywords: ["store data"]`. Then say "Click **Connect** on the Noibu card to sign in, then tell me when you're done and I'll pick up where we left off." No match or an empty card → no second card; say "Open **Connectors**, find **Noibu**, and click **Connect** to sign in. Tell me when you're done and I'll pick up where we left off." Never mention `/mcp` here.
  - Claude Code: say "Type `/mcp`, choose **plugin:noibu:noibu**, and select **Authenticate** to open the Noibu sign-in page. Tell me when you're done and I'll pick up where we left off."
  - When they're done, check again. Connected → resume the original request without re-asking. Still not connected → say the tools can take a new session to appear, and stop.
- **"Start a free trial":** reply only "[Start your free Noibu trial](https://www.noibu.com/free-trial-claude). Once your account is set up, run this again and choose **I have an account**." and stop.
- **Any other reply:** answer briefly and offer the question again.
- **Unattended (scheduled run):** no question or card; say "Noibu isn't connected, so this run couldn't read store data. Sign in to Noibu and the next run will work." and stop.

## Setup (always runs first)

1. **Noibu MCP** — run the Noibu connection check above.
2. **Domain** — UUID → use it. Name only → resolve. Nothing → list and ask. Capture the **platform** (Shopify, BigCommerce, etc.).
3. **Mode + window** — detect mode (below). Issue scans use the last 7 days; performance uses 30 days.
4. **TodoList** — create with mode-appropriate tasks.

There is no config file. Connector status is detected at runtime from tool availability; preferences are asked per session.

## Mode detection and routing

- **Proactive** — no specific issue given ("run tech diagnosis", "what's broken", a domain alone).
- **Reactive** — a specific issue alongside a domain: error name, metric + page, Noibu issue ID or console link, page URL, or a structured handoff. An issue number counts in any phrasing (`/tech-diagnosis fix #[id]`, `issue [id]`, `fix issue #[id] on [domain]`). Also connector reconfiguration requests.
- **Ambiguous** — ask: "Are you looking for a scan of what's broken across the store, or do you have a specific issue in mind?"

Button and typed prompts route straight to their flow, skipping setup where the context already exists:

| Prompt | Flow | Read (in `references/`) |
|---|---|---|
| Proactive scan | Scan and report | `scan.md`, `issue-rules.md`, `bot-traffic.md`, `platforms/[platform].md` (fallback `platforms/generic.md`), `performance.md` |
| `/tech-diagnosis fix …`, issue from the report | Analysis (Reactive; this prompt was the "Get fix" button before) | `analysis.md`, `issue-rules.md`, `errors.md`, `follow-ups.md` |
| `/tech-diagnosis fix …`, issue entered direct, or any other named error | Error breakdown | As above, plus `error-breakdown.md`, `bot-traffic.md` and the platform file |
| `/tech-diagnosis fix [LCP\|INP\|CLS] …`, or a named metric | Performance analysis | `analysis.md`, `performance.md`, `follow-ups.md` |
| `/tech-diagnosis draft pr …` | Draft PR | `report-actions.md`, `analysis.md`, `ticket.md`, `follow-ups.md`, plus `issue-rules.md` and `errors.md` (error) or `performance.md` (metric) |
| `/tech-diagnosis ticket …` | Create ticket | `report-actions.md`, `analysis.md`, `ticket.md`, plus `issue-rules.md` and `errors.md` (error) or `performance.md` (metric) |
| `/tech-diagnosis share with vendor #[id] …` | Share with vendor | `report-actions.md` |
| `Ignore issue #[id] …` | Ignore issue | `report-actions.md` |
| `Ignore performance insight …` · `Show ignored performance insights …` · `Un-ignore performance insight …` | Ignored performance insights | `report-actions.md` |
| `Show a session replay for #[id] …` | Session replay | `follow-ups.md` |
| `Schedule recurring tech scan for …` · `Schedule tech scan: …` | Schedule scan | `schedule-widget.md` |
| `Fetch response data …` · `Proceed with response data …` · `Skip response data …` | Response data | `follow-ups.md`; Proceed also needs `analysis.md` |
| `Apply fix to a preview theme …` · `Show me the fix …` | Step 5 flows | `follow-ups.md`; if this issue hasn't been analysed in this conversation, also the files for its `fix` row |
| `Technical analysis …` | Error breakdown | `error-breakdown.md`, `analysis.md`, `follow-ups.md` |
| `Open a ticket` · `Share findings` | Handoff | `ticket.md` · `share.md` |

Steps 1–3 are in `analysis.md`; Step 5, its flows and Step 6 are in `follow-ups.md`.

## Rules

- **No client-side data joins.** Each Noibu source on its own terms.
- **Don't overstate impact.** "Present in X sessions", not "blocking X users". Impact is occurrences and affected sessions only.
- **Plain language.** Translate Noibu labels; keep identifiers in code style. Name third-party services specifically, by the product name seen in the frame or request host.
- **Suppress citation sections**, except where a tool requires sources.
- **First visible output is the result**, never narration. Never narrate internals (tool names, query parameters, API states, filter logic, fallbacks). Retry silently.
- **Declined optional tools:** a code host, storefront connector, Claude in Chrome or web lookup only enriches the result. When the user declines one of these calls, that is a no to that tool only, not to the diagnosis: treat it as not connected for the rest of the conversation and continue automatically without it. Don't stop, ask how to proceed, retry it, or reach the same data another way. This doesn't cover a declined Noibu call, a declined write (pull request, ticket, theme or issue change), or a user who says to stop: those still stop.
- **Pause only at designated points:** the connector check (Reactive), the payload permission card (only after "Fetch response data"), and once after a closing offer or findings widget. Questions are open-ended text, except the connector check's Connect/Skip buttons, the payload card's Proceed/Skip buttons, and the share and ticket handoffs, which use `AskUserQuestion` as their reference files say.
- **After every `show_widget`, output one line only:** proactive "Select an option on a card above to get started."; closing offer "Select an option above, or choose another issue to fix."; payload card "Choose Proceed or Skip above." Exceptions: `fix_plan` is followed directly by `next_steps`; the Analysis widgets (`issue_glance`, `issue_sessions`, `issue_evidence`) are each followed directly by the next Analysis text section, and section 4 by `next_steps` (see Analysis output); and the error-breakdown widgets are followed directly by their next section.
- **Keep text visible.** Some apps shorten text written between tool calls to a summary, so the merchant never sees it. When a tool that sends text to the user verbatim is available (`SendUserMessage`, or similar; load it with ToolSearch if deferred), send every text block that sits between widgets or before a later tool call through it, in order, before the next widget: each Analysis text section, the Empty fetch reply, and any other prose the merchant must read. Send each block once, then don't repeat it in the final reply. When no such tool exists, write the text normally between the widgets. Never assume prose between tool calls is shown.
- **Page criticality is internal only:** Checkout > Cart > PDP > Collection > Home > Other. The order confirmation page is Other, not Checkout. Never a labeled field.
- **Never render a widget from memory.** After a compacted conversation, re-read this file and the flow's reference file first.
- **HTTP data:** only `httpData` already inside a fetched error detail is used without asking. `noibu_get_issue_http_payloads` / `noibu_get_session_http_payloads` are never called in a proactive scan, and in Get fix only through the response data flow (Step 5).
- **Connectors must belong to this store.** A code host (GitHub, GitLab, Bitbucket, Azure DevOps) counts only when a repository for this store's theme or storefront is found (search by store name, domain, or `Shopify.theme.name`). A storefront connector counts only when it returns this store (e.g. Shopify `get-shop-info` domain or name matches the Noibu domain). Never use context from another store.

## UI kit (every widget)

All widgets use CDS tokens so they work in light and dark mode. Start each widget with this `<style>` block (unused classes may be dropped) and use the classes instead of repeating inline styles:

```html
<style>
.tc{background:var(--surface-2);border:0.5px solid var(--border);border-radius:12px;overflow:hidden}
.tc-h{background:var(--surface-1);padding:8px 20px;border-bottom:0.5px solid var(--border);display:flex;align-items:center;justify-content:space-between}
.tc-b{padding:1rem 1.25rem}
.cap{font-size:11px;font-weight:500;color:var(--text-secondary);text-transform:uppercase;letter-spacing:.06em;margin:0 0 10px}
.ttl{font-size:15px;font-weight:500;margin:0 0 8px;color:var(--text-primary)}
.txt{font-size:14px;line-height:1.6;color:var(--text-secondary);margin:0 0 12px}
.meta,.small{font-size:12px;color:var(--text-secondary);margin:0 0 6px}
.mono{font-family:var(--font-mono);font-size:12px;color:var(--text-secondary);background:var(--surface-1);border-radius:6px;padding:8px 10px;margin:0 0 12px;word-break:break-word}
.btn{padding:6px 14px;font-size:13px;font-weight:500;color:var(--text-primary);background:var(--surface-1);border:0.5px solid var(--border);border-radius:6px;cursor:pointer}
.opt{display:block;width:100%;text-align:left;padding:12px 16px;font-size:14px;font-weight:500;color:var(--text-primary);background:var(--surface-1);border:0.5px solid var(--border);border-radius:var(--radius);cursor:pointer;margin-bottom:8px}
.opt[disabled]{opacity:.5;cursor:not-allowed}
.sub{display:block;font-size:12px;font-weight:400;color:var(--text-muted);margin-top:3px}
.chip{display:inline-flex;align-items:center;gap:5px;font-size:12px;padding:3px 10px;border-radius:var(--radius)}
.c-acc{background:var(--bg-accent);color:var(--text-accent)}.c-neu{background:var(--surface-1);color:var(--text-secondary)}.c-warn{background:var(--bg-warning);color:var(--text-warning)}.c-bad{background:var(--bg-danger);color:var(--text-danger)}.c-ok{background:var(--bg-success);color:var(--text-success)}.c-pro{background:var(--bg-pro);color:var(--text-pro)}
.sec{border-top:0.5px solid var(--border);padding-top:12px;margin-top:12px}
.lbl{font-size:13px;color:var(--text-secondary);margin:0 0 6px}
.sh{display:flex;align-items:center;gap:8px;font-size:15px;font-weight:500;color:var(--text-primary);margin:0 0 10px}
.sh i{display:inline-flex;align-items:center;justify-content:center;width:24px;height:24px;font-size:15px;border-radius:6px;background:var(--bg-accent);color:var(--text-accent)}
.sh .chip{margin-left:auto}
.gsec{border-top:0.5px solid var(--border);padding-top:16px;margin-top:16px}
.row{font-size:14px;line-height:1.5;color:var(--text-primary);margin:0 0 8px}.row b{font-weight:500}
.bad{color:var(--text-danger);font-weight:500}
.step{font-size:12px;padding:2px 8px;border-radius:var(--radius);background:var(--surface-1);border:0.5px solid var(--border);color:var(--text-primary)}
.acts{display:flex;flex-wrap:wrap;gap:6px}
.act{display:inline-flex;align-items:center;gap:5px;padding:4px 10px;font-size:12px;font-weight:500;color:var(--text-primary);background:var(--surface-1);border:0.5px solid var(--border);border-radius:6px;cursor:pointer;line-height:1.4}
.act i{font-size:14px;color:var(--text-secondary)}
.act[disabled]{opacity:.45;cursor:not-allowed}
.code{font-family:var(--font-mono);font-size:12px;line-height:1.6;background:var(--surface-1);border-radius:var(--radius);padding:10px 12px;overflow-x:auto;white-space:pre;color:var(--text-primary);margin:0 0 6px}
</style>
```

Icons are Tabler outline (`<i class="ti ti-…" aria-hidden="true">`, 14px in chips). Begin every widget with a visually hidden `<h2>` summarising it.

## Cards (`show_widget`)

This skill renders its cards with `mcp__visualize__show_widget`. That tool can be missing on one turn and present on the next, so whether cards work is a fact about **this turn**, never about the thread.

- **Check fresh before every card.** Right before each `show_widget` call, run ToolSearch `select:mcp__visualize__show_widget,mcp__visualize__read_me`. Never reuse an earlier turn's result, and never trust an earlier message in the thread (your own included) that said cards couldn't be shown.
- **Not found: refresh once, then fall back.** Call `RefreshMcpTools` if it is in your tool list and repeat the ToolSearch once. Still not found → use the fallback below. No further retries on this turn; the next card checks fresh again.
- **Never narrate it.** Don't name the tool, and don't say cards or widgets were unavailable or couldn't render. The fallback is simply the output.
- **Fallback.** Give the card's content as concise chat text, the summary and findings once each, and ask the card's question with `AskUserQuestion` using the card's button labels in the same order (four at most; name the rest in the question text). Links (View in Noibu, sources) stay as markdown links; a code change or diff goes in a fenced code block; charts become a short ranked list with counts and percentages. The one-line follow-ups in Rules don't apply to a fallback. A step in a reference file that gives its own fallback wins. In a scheduled run nobody is there to answer: skip the question and carry on as the task prompt says.
