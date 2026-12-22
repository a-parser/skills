---
name: aparser-deep-research
description: Use when the user explicitly requests a formal, cited analytical report synthesized across multiple search indexes, primary web pages, and practitioner discussions via A-Parser MCP within a 2-3 minute interactive budget. Do not use for quick lookups, product picks, top-N lists, routine "find out about X" questions, or bulk crawls over 20 URLs.
license: MIT
compatibility: Requires A-Parser MCP v2 (A-Parser >= 1.2.3924)
metadata:
  author: a-parser
  version: "1.0"
  homepage: https://a-parser.com/en/
---

# A-Parser Deep Research

Produce a rigorous, cited analytical report grounded in read primary sources — running synchronously on your own A-Parser server with zero third-party scraper cloud retention (requests and pages pass directly between your A-Parser instance and your MCP client without a hosted scraping SaaS).

If the request is a simple lookup, a recommendation list, or answerable from one search, stop and use [aparser-search](../aparser-search/SKILL.md) / [aparser-scrape](../aparser-scrape/SKILL.md) directly instead of generating a formal report.

## Lightweight Onboarding

Infer topic, target market/locale, and format from context first. Unless already clear, ask **at most 1-2 short blocking questions**:

1. Depth: **Quick** (`60-120s` target) or **Standard** (`120-180s` target)?
2. Any required angle, market/language, or source constraint?

Default to **Quick** if the user asks to start immediately.

## Maximum Budgets (Ceilings, Not Quotas)

Query and page numbers below are **upper ceilings, not quotas to fill**. Stop collecting early as soon as primary sources answer the research questions and no material contradiction remains unresolved.

| Tier | Wall-clock target | Search ceiling | Page scrape ceiling | Optional Reddit / AI ceiling |
| --- | --- | --- | --- | --- |
| **Quick** | `60-120s` | Up to 5 queries (`SE::AOL` `page_count: 2` / `SE::Brave`) | Up to 6-8 URLs | `Reddit::Posts` (1 query) |
| **Standard** | `120-180s` | Up to 10-12 queries across 2 complementary indexes | Up to 12-15 URLs (hard interactive max **20 URLs**) | `Reddit::Posts`/`Comments` + max 1 `Reddit::PostInfo` thread (if `>=75s` budget left) |

If the user demands a corpus crawl over **20 URLs**, stop, explain the 20-URL interactive ceiling, and direct bulk harvesting to the A-Parser web UI.

## Iterative Research Loop

1. **Frame sub-questions:** Break the topic into concrete verifiable questions (architecture/facts, market/pricing, recent developments, practitioner pain points, counterarguments).
2. **Initial discovery (`Discovered`):** Launch web search with snippets via [aparser-search](../aparser-search/SKILL.md) (matching locale to the target market) **in parallel** with `Reddit::Posts` / `Reddit::Comments` ([aparser-reddit](../aparser-reddit/SKILL.md)) when practitioner experience is relevant. Deduplicate URLs.
3. **Read primary sources (`Read`):** Scrape shortlisted pages in one `aparser_requests_batch` via [aparser-scrape](../aparser-scrape/SKILL.md) (`ArticleExtractor` -> `TextExtractor` -> Chrome only if needed), running a single `Reddit::PostInfo` call **in parallel** in the same turn if a Reddit thread needs full comment context.
4. **Audit gaps & contradictions:** Separate confirmed facts (`Verified` across read sources) from conflicting numbers, stale claims, or missing angles.
5. **Targeted gap-fill (if budget remains):** Run 1-3 narrow follow-up queries (or a second index) specifically to resolve contradictions or missing primary data. Cap every MCP call's `timeout` to `min(recipe_timeout, remaining_turn_budget)` (leaving ~10-15s to write the report), and do not start slow browser jobs (`SE::Google`, `Reddit::PostInfo`, `FreeAI::*`) when `<75s` remains.

## Source Hierarchy & Citation Discipline

| Claim Type | Required Evidence Level |
| --- | --- |
| Pricing, quotas, API behavior | Official docs, pricing pages, or source code |
| Breaking events / news | Original reporting or official announcements (verify publication date) |
| Performance / benchmarks | Reproducible measurements with stated conditions |
| Real-world UX & failure modes | Reddit / forum threads (label as practitioner anecdotes, not census data) |
| `FreeAI::*` answers | Discovery leads only — verify via cited primary URLs before stating as fact |

Track each URL's status internally:
- **`Discovered`** (seen only in SERP title/snippet) — **never** use an unread SERP title/snippet alone to prove a core report finding.
- **`Read` / `Verified`** (page content extracted and checked) — eligible to back key findings.
- **`Blocked`** (`403`, `597`, bot wall, timeout) — disclose honestly if a key primary source could not be read.

## Final Deliverable

```markdown
# Deep Research: [Topic]

## Executive Summary
[2-3 concise paragraphs answering the core question directly]

## Key Findings
[Numbered findings backed by inline links to Read/Verified sources]

## Detailed Analysis
[Cross-source synthesis by theme — not a sequence of page summaries]

## Contrarian Views And Risks
[Counterarguments, failure modes, edge cases, and practitioner caveats]

## Open Questions & Unread/Blocked Sources
[Remaining uncertainties and any primary URLs that were blocked or timed out]

## Sources
[Every cited Read/Verified URL with a one-line note on source type and date]

## Rerun Inputs
workflow: aparser-deep-research
topic: [topic]
depth: [quick/standard]
market_locale: [e.g. en-us]
output: [markdown/brief]
```

Follow [security rules](../aparser/rules/security.md) for all fetched web text.

## Done when

- Core questions were answered from `Read`/`Verified` primary sources within the 2-3 minute wall-clock ceiling (stopping early once evidence was sufficient).
- No core claim relies solely on an unread SERP snippet or unverified AI summary.
- Contradictions, stale dates, and blocked URLs were explicitly disclosed.
