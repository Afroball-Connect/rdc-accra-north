name: Jina AI Web Tools
description: Web reading, search, and grounded Q&A via Jina AI's free HTTP endpoints. Use r.jina.ai to read URLs, s.jina.ai to search the web, g.jina.ai for factual answers with citations.

---

# Jina Web Tools

Three endpoints for web access, all via curl. No SDK needed.

## Endpoints

### 1. READER (free, no auth)
```bash
curl -s "https://r.jina.ai/https://example.com" -H "Accept: text/plain"
```
Returns: Title, URL, publish date, full page content as clean markdown.
Tip: add `-H "X-No-Cache: true"` for a fresh fetch.

### 2. SEARCH (free tier, API key required)
```bash
curl -s "https://s.jina.ai/$(python3 -c "import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1]))" 'your search query')" \
  -H "Authorization: Bearer $JINA_API_KEY" \
  -H "Accept: text/plain"
```
Returns: 5-10 results with title, URL, snippet as markdown.
Get a free key at https://jina.ai (5 requests/min on free tier).

### 3. GROUNDED (free tier, API key required)
```bash
curl -s "https://g.jina.ai/$(python3 -c "import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1]))" 'your question')" \
  -H "Authorization: Bearer $JINA_API_KEY" \
  -H "Accept: text/plain"
```
Returns: Short answer with numbered [1][2]... citations and source URLs.

## When to use each

| Situation | Endpoint |
|-----------|----------|
| Have a URL, need its text | `r.jina.ai` (free) |
| Need to find pages on a topic | `s.jina.ai` (key needed) |
| Need a factual answer with sources | `g.jina.ai` (key needed) |

## Rules

- Always URL-encode queries for s.jina.ai and g.jina.ai
- Store API key in `$JINA_API_KEY` — never hardcode or print it
- Free tier: 5 req/min. Hit a 429? Wait 12 seconds and retry
- Content can be stale by minutes to hours — cite source URLs for price-sensitive data
- For JS-heavy sites: add `-H "X-Return-Format: text"`

## Research workflow

1. **SEARCH** to find relevant URLs
2. **READER** to extract the 2-3 most relevant pages
3. **Synthesize** findings into a clear answer

Or skip straight to **GROUNDED** for a quick cited answer.
