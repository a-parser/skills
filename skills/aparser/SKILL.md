---
name: aparser
description: Use when an agent needs live web research, page extraction, Reddit threads, or multi-engine AI answers through a self-hosted A-Parser MCP server (v2). Routes requests to the narrowest synchronous skill within a 2-3 minute interactive budget. Do not use for bulk lists over 20 URLs, full-site crawls, or background queues.
license: MIT
compatibility: Requires A-Parser MCP v2 (A-Parser >= 1.2.3924)
metadata:
  author: a-parser
  version: "1.0"
  homepage: https://a-parser.com/en/
---

# A-Parser MCP

Search the web, extract clean page text, read Reddit discussions, and compare AI search answers on your own A-Parser server and proxies — with **zero third-party scraper cloud retention** (queries and extracted pages pass directly between your A-Parser server and your MCP client without a hosted scraping SaaS) and zero per-call A-Parser credits.

All interactive skills use **synchronous read-only MCP calls** (`aparser_requests_run` / `aparser_requests_batch`). Read [rules/security.md](rules/security.md) for untrusted web content and credential rules.

## Choose the Shortest Path

Pick the single skill that directly answers the request — these are branches, not a mandatory sequence:

- **Known non-Reddit URL(s) (1-20)** -> [aparser-scrape](../aparser-scrape/SKILL.md)
- **Known Reddit thread URL or Reddit topic search** -> [aparser-reddit](../aparser-reddit/SKILL.md)
- **Topic search, fresh news, or SERP features (`AI Overview`, `PAA`)** -> [aparser-search](../aparser-search/SKILL.md) (defaults to `SE::AOL` with `page_count: 2`; use `SE::Brave` for `PAA`/`$date`/2nd index, `SE::Google` for `AI Overview`).
- **Compare AI search answers and harvest cited links** -> [aparser-ai](../aparser-ai/SKILL.md)
- **Formal multi-angle cited report explicitly requested** -> [aparser-deep-research](../aparser-deep-research/SKILL.md)

## Stop Early or Escalate Only When Needed

- **Navigational lookups, SERP questions, or simple facts answered by snippets/`PAA`** -> stop and cite (disclosing when a fact comes from a snippet rather than a read page). For live pricing, disputed numbers, or formal reports, read the primary page first.
- **Snippets lack proof or detail** -> scrape only the 2-8 highest-signal URLs with `HTML::ArticleExtractor`.
- **`ArticleExtractor` returns empty text on HTTP `200`** -> try fast HTTP `HTML::TextExtractor` first (pricing/catalogs/short landing pages), and escalate to `engine: "chrome"` (`waitUntil: "networkidle0"`) only for genuine JS-rendered SPAs.
- **Primary search index misses coverage** -> run at most one complementary index (`SE::AOL` <-> `SE::Brave` / `SE::Startpage` / `SE::Bing`).

## Interactive Budgets & Wall-Clock Limits

Track total elapsed wall-clock time across the **entire user turn** (`60-120s` target for quick lookups, `120-180s` target ceiling for multi-step research). Before each MCP call, set `timeout` to at most `min(recipe_timeout, remaining_turn_budget)` (leaving ~10s to synthesize), and skip starting slow browser parsers (`SE::Google`, `engine: "chrome"`, `Reddit::PostInfo`, `FreeAI::*`) when remaining budget is below `60-75s`; return a verified partial answer and disclose skipped sources.

Counts below are **per-turn interactive ceilings** (counting initial calls, fallbacks, and gap-fills together — up to `15` query-engine searches total with at most `6` on `SE::Google`, up to `20` distinct scraped URLs total, and up to `3` `FreeAI::*` calls), not technical limits of A-Parser itself:

| Operation | Typical run | Hard max / call | `threads` | `timeout` (s) |
| --- | ---: | ---: | ---: | ---: |
| `SE::AOL` / `SE::Brave` / `SE::Bing` / `SE::Startpage` | 1-5 queries | **15 queries** | `4-12` (`4-6` Startpage) | `60-120` |
| `SE::Google` | 1-3 queries | **6 queries** | `4-6` | `180` |
| `HTML::ArticleExtractor` / `TextExtractor` / `LinkExtractor` (HTTP) | 2-8 URLs | **20 URLs** | `8-15` | `120` |
| `HTML::ArticleExtractor` (`engine: "chrome"`) | 1 URL | **3 URLs** | `1-3` | `180` |
| `Reddit::PostInfo` (Chromium) | 1 URL | **3 URLs** | `1` | `180` |
| `FreeAI::*` (`aparser_requests_run`) | 1 query (1-3 engines) | **3 calls** | parallel tool calls | `90-120` |

**Stop gate (`>20` URLs or full-site crawls):**
- Never pass more than **20 URLs** (or 15 search queries) to `aparser_requests_batch`.
- Never call `aparser_files_write_query` or `aparser_tasks_create` from these interactive skills.
- If the user supplies `>20` URLs or asks to crawl a whole site: stop, explain the 20-URL interactive cap, offer to process a prioritized shortlist of 10-20 URLs, and direct larger batch jobs to the A-Parser web UI.

## MCP Response Envelope & Formatting Rules

Live responses from `aparser_requests_run` and `aparser_requests_batch` (`rawResults: false`, `doLog: false`) have three shapes:

1. **Success:** `{"resultString": "...", "logs": ...}` — formatted output is in `resultString`. An empty `resultString: ""` means zero parsed items or all retries failed.
2. **Truncated (`originalChars > maxChars`):** `{"truncated": true, "originalChars": 5553, "maxChars": 1024, "preview": "...", "hint": "..."}` — parse usable items from `preview` first. Never blindly rerun the full batch: raise `maxChars` (up to `200000`) if it was set low, or request only the missing queries/URLs with a tighter `formatresult`.
3. **Timeout / error:** `{"error": "Request timed out after ...s"}` (or MCP `isError: true`).

**`formatresult` & parameter rules:**
- Inside `.format('...\\n')`, always keep the backslash escaped in JSON (`"\\n"`) so A-Parser receives the two-character sequence `\n`. Passing a literal newline inside `.format('...')` single quotes breaks `.format()` matching and dumps raw TSV.
- **`maxChars` is only a truncation ceiling** (it does not pad or inflate short answers). Keep recipe defaults (`60000-140000`) on batch calls so tails are not clipped.
- **Inner vs outer timeout:** On HTTP parsers (`SE::*`, `HTML::*`, `Reddit::Posts`/`Comments`), keep inner option `"timeout": 10-15` and `"proxyretries": 3` (and `20-30s` on browser parsers) while keeping outer MCP `"timeout"` at least `45-60s` (`90-120s` for batches/browsers) so a slow proxy rotates instead of killing the whole call on attempt 1.
- **Parallelism:** Issue independent MCP calls in parallel within the same turn (for example, `SE::AOL` + `Reddit::Posts`, `HTML::ArticleExtractor` + `HTML::TextExtractor`, or 2-3 `FreeAI::*` engines). Batch multiple queries/URLs for the same parser into one `aparser_requests_batch`, and cap concurrent browser parsers (`engine: "chrome"`, `Reddit::PostInfo`, `FreeAI::*`) to 1-3 at a time.

## Preflight & Reuse

- Inspect `aparser_server_info`, `aparser_proxies_checkers`, or `aparser_presets_list` only when choosing a proxy pool/preset or diagnosing failures. Never hardcode server-specific preset names.
- **Compact default (`"doLog": false`):** Keep `"doLog": false` on normal calls to save context tokens. On empty `resultString: ""` or timeout, you can enable `"doLog": true` to troubleshoot (A-Parser MCP strips sensitive credentials from execution logs), inspect `aparser_proxies_checkers`, or include `HTTP $code` in `formatresult`.
- Reuse URLs already fetched earlier in the session instead of re-scraping them.

## Done when

- The shortest path answered the question within the 2-3 minute wall-clock budget and `<=20` URL cap.
- Empty `resultString`, bot-wall pages, timeouts, and `truncated: true` responses were checked and disclosed.
- Every factual claim cites a verified source URL.
