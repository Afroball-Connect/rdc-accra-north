# Jina Web Tools — How to Use

You have access to Jina AI's free HTTP endpoints for web reading, searching, and grounded Q&A. Use them via curl (or any HTTP client). No SDK needed.

## The 3 endpoints

### 1. READER — extract clean markdown from any URL
Use when: you have a specific URL and need its content as clean text.
Auth: NONE (free).

```bash
curl -s "https://r.jina.ai/https://example.com" \
  -H "Accept: text/plain"
```

Returns: Title, URL source, publish date, and full page content as markdown.
Tip: add `-H "X-No-Cache: true"` to bypass Jina's cache and get a fresh fetch.

### 2. SEARCH — run a web search, get results as markdown
Use when: you don't have a URL and need to find pages on a topic.
Auth: FREE API key required (get one at https://jina.ai — 5 requests/min on free tier).

```bash
curl -s "https://s.jina.ai/$(python3 -c "import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1]))" 'latest base chain gas fees')" \
  -H "Authorization: Bearer YOUR_JINA_API_KEY" \
  -H "Accept: text/plain"
```

Returns: 5-10 search results, each with title, URL, and a snippet — formatted as markdown.
Tip: URL-encode the query. Add `-H "X-Retain-Images: none"` to strip image markdown.

### 3. GROUNDED — get an answer with citations
Use when: you need a factual answer backed by live web sources.
Auth: FREE API key required.

```bash
curl -s "https://g.jina.ai/$(python3 -c "import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1]))" 'what is the current ethereum price')" \
  -H "Authorization: Bearer YOUR_JINA_API_KEY" \
  -H "Accept: text/plain"
```

Returns: a short answer paragraph followed by numbered [1] [2] ... citations with source URLs.

## Decision rules

| Need                         | Endpoint  |
|------------------------------|-----------|
| I have a URL, want its text  | r.jina.ai |
| I need to find pages         | s.jina.ai |
| I need a factual answer      | g.jina.ai |

Typical research flow: SEARCH to find URLs → READER to extract the 2-3 most relevant pages → synthesize. GROUNDED is a shortcut when you just want a quick cited answer.

## Rules

- ALWAYS URL-encode query strings for s.jina.ai and g.jina.ai. Spaces become %20 or +.
- The API key for search/grounded is free — sign up at jina.ai. Store it in an env var `$JINA_API_KEY` and reference it as `-H "Authorization: Bearer $JINA_API_KEY"`. Never hardcode or print the key.
- Free tier rate limit: 5 requests/minute. If you hit a 429, wait 12 seconds and retry.
- For paywalled or JS-heavy sites, try `-H "X-Return-Format: text"` and `-H "X-With-Generated-Alt: false"`.
- Jina content can be stale by minutes to hours. For price-sensitive data (token prices, gas, news), say "as reported" and cite the source URL — do not present it as real-time truth.

## Minimal working example (search + read)

```bash
# 1. Search
curl -s "https://s.jina.ai/$(python3 -c "import urllib.parse; print(urllib.parse.quote('lisa kim memecoin base chain'))")" \
  -H "Authorization: Bearer $JINA_API_KEY" -H "Accept: text/plain"

# 2. Pick a result URL, then read it in full
curl -s "https://r.jina.ai/https://the-result-url-here.com" -H "Accept: text/plain"
```

Start every web-lookup task this way unless the user gives you a direct URL — in which case go straight to READER.
