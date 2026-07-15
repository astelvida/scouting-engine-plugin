# Tool Map — Exact MCP Tool Names & Fallback Chains

Primary stack: **Apify** (scraping/enrichment), **Apollo** (contact/lead enrichment), **WebSearch** (always-available discovery). **Chrome** and **Clay** are optional fallbacks — use only when the primary chain fails or is not connected.

## Search & Scraping

| Task | Primary Tool | Fallback | Notes |
|---|---|---|---|
| General web search | `WebSearch` | — | Natural language queries. Always available. |
| Scrape full page / read PDF | `mcp__Apify__apify-slash-website-content-crawler` | `mcp__Apify__apify-slash-ai-web-scraper` | Use for regulatory PDFs, sandbox pages, TED notices, CORDIS pages |
| AI-assisted scrape (unstructured pages) | `mcp__Apify__apify-slash-ai-web-scraper` | `WebFetch` | Use when CSS selectors are unreliable or page is JS-rendered |
| Google search + parse | `mcp__Apify__apify-slash-google-search-scraper` | `WebSearch` | Structured search results with metadata |
| Structured web scrape | `mcp__Apify__apify-slash-web-scraper` | `WebFetch` | URL + CSS selectors, known page structure |
| Website content crawl | `mcp__Apify__apify-slash-website-content-crawler` | `WebFetch` | Multi-page crawl |
| Direct URL fetch (fast, simple) | `WebFetch` | Chrome (optional) | Use for known stable URLs; faster than Apify for single pages |

## LinkedIn (requires Apify)

| Task | Tool | Fallback |
|---|---|---|
| Company info | `mcp__Apify__harvestapi-slash-linkedin-company` | WebSearch `site:linkedin.com/company/[slug]` |
| Person profile | `mcp__Apify__dev_fusion-slash-Linkedin-Profile-Scraper` | WebSearch `site:linkedin.com/in/[slug]` |
| Job listings | `mcp__Apify__curious_coder-slash-linkedin-jobs-scraper` | WebSearch `site:linkedin.com/jobs` |
| Company posts | `mcp__Apify__apimaestro-slash-linkedin-company-posts` | WebSearch |
| Person posts | `mcp__Apify__apimaestro-slash-linkedin-profile-posts` | WebSearch |

## Notion

| Task | Tool |
|---|---|
| Search across DB | `notion-search` |
| Fetch specific page | `notion-fetch` |
| Create new page | `notion-create-pages` |
| Update existing page | `notion-update-page` |
| Query DB with filters | `notion-query-database-view` |

## Gmail

| Task | Tool |
|---|---|
| Create draft | `gmail_create_draft` |
| Search messages | `gmail_search_messages` |
| Read message | `gmail_read_message` |
| Get profile | `gmail_get_profile` |

## Enrichment

| Task | Primary Tool | Fallback |
|---|---|---|
| Business enrichment | `mcp__Vibe_Prospecting__enrich-business` | Apify LinkedIn company |
| Lead / contact enrichment | Apollo `apollo:enrich-lead` | Clay enrichment table (optional) |
| Email discovery | `mcp__Apify__code_crafter-slash-leads-finder` | Apollo `apollo:enrich-lead` |
| Prospecting / list build | Apollo `apollo:prospect` | Clay (optional) |

## Optional Fallbacks (use only when primary chain fails)

| Fallback | When to use |
|---|---|
| **Chrome** (browser automation: navigate + read page text) | JS-heavy pages that Apify/WebFetch cannot render; interactive portals (some national procurement sites). Optional — do not require it. |
| **Clay** | Bulk enrichment / waterfall lookups when Apollo + Apify return thin data. Optional — only if the workspace has a Clay table connected. |

## Fallback Hierarchy

When a primary tool is unavailable or errors:

1. **Apify actor fails** -> Fall back to `WebSearch` with equivalent query
2. **WebSearch fails** -> Try `WebFetch` on known URLs directly
3. **WebFetch fails** -> Try Chrome (optional) — navigate + read page text
4. **Apollo enrichment thin** -> Try Clay (optional) if connected
5. **Notion MCP fails** -> Stop and report — cannot proceed without DB access
6. **Gmail MCP fails** -> Skip outreach step, note in report

Always check if Apify is connected before attempting Apify tools. If not connected, use WebSearch as primary for all scan tasks. Chrome and Clay are never required — treat them as graceful degradation only.
