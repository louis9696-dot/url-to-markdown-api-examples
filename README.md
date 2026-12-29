# URL to Markdown API Examples

Convert any public webpage URL into clean, LLM-ready Markdown with optional metadata.

- **RapidAPI Hub (500 free req/mo):** https://rapidapi.com/LohWeiKhin/api/url-to-markdown-api3
- **Modes:** `auto` (default: fast first, fallback to browser), `fast` (HTTP + trafilatura), `browser` (Playwright JS rendering; `render` accepted as an alias)

## 1. cURL Quickstart (Linux / macOS / Git Bash)

```bash
curl -X POST "[https://url-to-markdown-api3.p.rapidapi.com/v1/extract](https://url-to-markdown-api3.p.rapidapi.com/v1/extract)" \
  -H "Content-Type: application/json" \
  -H "X-RapidAPI-Key: YOUR_RAPIDAPI_KEY" \
  -H "X-RapidAPI-Host: url-to-markdown-api3.p.rapidapi.com" \
  -d '{
    "url": "[https://docs.python.org/3/library/asyncio.html](https://docs.python.org/3/library/asyncio.html)",
    "mode": "auto",
    "include_metadata": true
  }'
