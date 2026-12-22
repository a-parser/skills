# A-Parser MCP Skills

Agent skills for **self-hosted web search, clean-text extraction, native Reddit threads, and multi-engine AI comparison** powered by [A-Parser](https://a-parser.com/en/) built-in MCP v2 — with **zero third-party scraper cloud retention** (queries, objectives, and extracted pages pass directly between your A-Parser server and your MCP client without a hosted scraping SaaS in the middle).

Designed as a flat, harness-agnostic catalog (`SKILL.md` prompts stay free of marketing copy and hardcoded server presets), with unified interactive ceilings (`2-3 min` turn budget, `<=15` search queries, `<=20` scraped URLs), live-verified MCP response envelopes, and explicit `Done when` checks.

## Skill Catalog

### Core Skills (100% Synchronous Read-Only Mode)

| Skill | Purpose | MCP Tools Used |
| --- | --- | --- |
| [`aparser`](./skills/aparser/SKILL.md) | **Router & guardrails:** shortest-path routing, wall-clock budget, `<=20` URL stop gate, MCP response envelope, [security rules](./skills/aparser/rules/security.md) | Routes to skills below |
| [`aparser-search`](./skills/aparser-search/SKILL.md) | Multi-index search, snippets, breaking news, `People Also Ask`, `AI Overview` (`SE::Brave`, `SE::AOL`, `SE::Bing`, `SE::Startpage`, `SE::Google`) | `aparser_requests_run` / `aparser_requests_batch` |
| [`aparser-scrape`](./skills/aparser-scrape/SKILL.md) | Clean text & internal link extraction (`HTML::ArticleExtractor` -> `HTML::TextExtractor` -> Chrome SPA fallback; `HTML::LinkExtractor`) | `aparser_requests_run` / `aparser_requests_batch` |
| [`aparser-reddit`](./skills/aparser-reddit/SKILL.md) | Native Reddit posts, comments, and bounded nested comment trees (`Reddit::Posts`, `Reddit::Comments`, `Reddit::PostInfo`) | `aparser_requests_run` |
| [`aparser-ai`](./skills/aparser-ai/SKILL.md) | Single or parallel multi-engine AI answers & citations (`FreeAI::BraveAI`, `DuckAI`, `Gemini`, `ChatGPT`, `GoogleAI`, `BaiduAI`) | `aparser_requests_run` (parallel tool calls) |

### Workflow Skills

| Skill | Purpose |
| --- | --- |
| [`aparser-deep-research`](./skills/aparser-deep-research/SKILL.md) | Iterative cited research report (`Quick` 60-120s / `Standard` 120-180s) with gap-fill verification, source hierarchy, and `Discovered` vs `Read` citation rules |

*(Note: the `<=20` URL and `<=15` query caps are interactive skill budgets designed for 2-3 minute agent turns and MCP's `200,000`-char response ceiling — not technical limits of A-Parser itself. Bulk asynchronous pipelines for 100-100,000+ URLs use A-Parser's task queue / web UI separately.)*

## Live Benchmark Highlights vs Firecrawl

Measured on A-Parser `1.2.3924` (built-in MCP v2):

- **Zero third-party scraper cloud retention:** `firecrawl-local` keeps only 5 routes local (`scrape`, `map`, `crawl`, `batch/scrape`, `health`); `/v2/search`, blocked pages, and Alexandria route through Firecrawl Cloud when cloud access is configured. With A-Parser MCP, no separate hosted scraping service sits in the middle: queries reach the selected websites, search engines, or AI providers from your A-Parser server through your configured network, and results return directly to your MCP client.
- **4.1-4.4x fewer characters (~4x fewer input tokens) on the same 8 URLs:** Firecrawl `markdown` (`onlyMainContent: true`) returned **314,486 chars** (~78.6k est. tokens) vs A-Parser `HTML::ArticleExtractor` `$textContent` at **71,779-77,411 chars** (~18-19.3k est. tokens).
- **Speed & depth:** On 5 SEO/e-comm queries, `SE::Brave` ran in **8-19s** returning **100 unique URLs** (20/query on page 1) and `SE::AOL` ran in **3s** (`5/5`, 32 URLs on a rotating proxy pool), vs Firecrawl Cloud `limit=10` in **12.6s** (50 URLs, 10 credits) and `limit=20` in **6.2s** *(warm cache, 98 unique URLs, 20 credits)*. *(Honest trade-off: Firecrawl Cloud is faster on a single ad-hoc lookup at 2.22s, and browser-backed `SE::Google` is slower.)*
- **Breaking-news freshness (2 NYTimes stories, 4 queries):** `SE::AOL` hit the exact NYTimes URL at `#1` on **2/2** queries for a 1.13h-old breaking story and **2/2** queries for a 24.44h-old story (**4/4 total**); `SE::Google` hit **`#1/#2/#1`** and `SE::Bing (en/us)` hit **`#2/#1/#1`**. Firecrawl Cloud (`instant`) missed both 1.13h queries and the 24.44h exact headline (`#8` only on the paraphrased 24.44h query) while surfacing Facebook group posts.
- **Native self-hosted Reddit:** `firecrawl_scrape` rejects Reddit (`currently not supported`); Firecrawl Cloud supports Reddit only via paid third-party **Alexandria** providers (`scrapecreators`, 1 credit/call; cloud-backed, not offline). A-Parser extracts Reddit natively at **$0 A-Parser credits** (`Reddit::Posts` 8s, `Reddit::Comments` 26s, `Reddit::PostInfo` 66s/1 URL with nested `id -> parentId` comments).

## Requirements

- **A-Parser** with built-in MCP v2 (`A-Parser >= 1.2.3924` recommended — removes the earlier 120s internal synchronous timeout; stdio bridge available via [`@a-parser/mcp-server`](https://github.com/a-parser/mcp-server)). See the [A-Parser MCP documentation](https://a-parser.com/docs/en/api/mcp).
- **Linux note for browser parsers:** On Ubuntu 23.10+/24.04+, `engine: "chrome"` (`HTML::ArticleExtractor`) and `Reddit::PostInfo` require an AppArmor `userns` profile for Playwright Chromium (otherwise `No usable sandbox!`). Plain HTTP search, `HTML::ArticleExtractor`, `HTML::TextExtractor`, `HTML::LinkExtractor`, `Reddit::Posts`, and `Reddit::Comments` do not need Chromium.
- **Proxy tip:** For `SE::Google`, `SE::Startpage`, `SE::AOL`, and `SE::DuckDuckGo`, use a rotating proxy checker with `proxyStrategy: "random"` and `proxyretries: 10`.

## Installation & MCP Connection

1. Connect your MCP client to your A-Parser MCP v2 endpoint (use HTTPS/TLS or a private VPN/SSH tunnel for remote servers; `http://127.0.0.1:9091/mcp` for local):

```bash
claude mcp add --transport http aparser https://aparser.example.com/mcp \
  --header "Authorization: Bearer YOUR_API_PASSWORD"
```

2. Install the skills via the Agent Skills CLI (`npx skills`) or copy the folders directly:

```bash
# Option A: Install via npx skills (from GitHub repo)
npx skills add a-parser/skills

# Option B: Manual copy — Claude Code / compatible global skills
mkdir -p ~/.claude/skills && cp -r skills/aparser* ~/.claude/skills/

# Option C: Manual copy — Project-local skills (.agents / Cursor / Codex / AGY)
mkdir -p .agents/skills && cp -r skills/aparser* .agents/skills/
```

Add `.aparser/` to `.gitignore` if your agent writes intermediate outputs to disk.

## Optional: Allowlist Read-Only MCP Tools

Every skill in this pack works **100% without `aparser_tasks_create` or `aparser_files_write_query`**, relying exclusively on read-only MCP tools (`readOnlyHint: true`):
- `aparser_requests_run`
- `aparser_requests_batch`
- `aparser_server_info`
- `aparser_proxies_checkers`
- `aparser_presets_list`

Restricting your MCP client allowlist to these five tools (and disabling `aparser_tasks_*` and `aparser_files_write_query`) blocks background task creation and server-side query file writes through MCP.
