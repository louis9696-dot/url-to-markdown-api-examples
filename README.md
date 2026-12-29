# URL to Markdown API Examples

Convert any public webpage URL into clean, LLM-ready Markdown with optional metadata.

- **RapidAPI Hub (500 free req/mo):** https://rapidapi.com/LohWeiKhin/api/url-to-markdown-api3
- **Modes:** `auto` (default: fast first, fallback to browser), `fast` (HTTP + trafilatura), `browser` (Playwright JS rendering; `render` accepted as an alias)

## 1. cURL Quickstart (Linux / macOS / Git Bash)

```bash
curl -X POST "https://url-to-markdown-api3.p.rapidapi.com/v1/extract" \
  -H "Content-Type: application/json" \
  -H "X-RapidAPI-Key: YOUR_RAPIDAPI_KEY" \
  -H "X-RapidAPI-Host: url-to-markdown-api3.p.rapidapi.com" \
  -d '{
    "url": "https://docs.python.org/3/library/asyncio.html",
    "mode": "auto",
    "include_metadata": true
  }'
```

## 2. Windows PowerShell Quickstart

> **Note:** Running `curl.exe` with single-quoted JSON in Windows PowerShell strips inner double quotes and causes a `JSON decode error`. Use `Invoke-RestMethod` instead:

```powershell
$headers = @{
  "Content-Type"    = "application/json"
  "X-RapidAPI-Key"  = "YOUR_RAPIDAPI_KEY"
  "X-RapidAPI-Host" = "url-to-markdown-api3.p.rapidapi.com"
}
$body = @{
  url              = "https://docs.python.org/3/library/asyncio.html"
  mode             = "auto"
  include_metadata = $true
} | ConvertTo-Json

Invoke-RestMethod -Method Post -Uri "https://url-to-markdown-api3.p.rapidapi.com/v1/extract" -Headers $headers -Body $body
```

## 3. Response Example

```json
{
  "url": "https://docs.python.org/3/library/asyncio.html",
  "engine": "fast",
  "cached": false,
  "elapsed_ms": 170,
  "char_count": 3363,
  "markdown": "`asyncio` — Asynchronous I/O\n\nasyncio is a library to write **concurrent** code using the **async/await** syntax...",
  "metadata": {
    "engine": "fast",
    "char_count": 3363,
    "title": "asyncio — Asynchronous I/O",
    "author": "",
    "date": "2026-12-29"
  }
}
```

## 4. Status Codes

| Status Code | Meaning | Suggested Handling |
| :--- | :--- | :--- |
| `200` | Success | Read `markdown` and `metadata` fields (check `char_count > 0`). |
| `415` | Unsupported Media Type (e.g., PDF, image, non-HTML) | Skip the URL or route to a fallback branch instead of retrying. |
| `429` | Rate Limit / Concurrency Queue Full | Wait briefly and retry with backoff. |
| `502` | Upstream Fetch / Render Failure | Retry up to 2–3 times with a short delay. |

## 5. n8n Workflow Import & Error Handling

1. Open your n8n workflow canvas.
2. Click the **`...`** menu in the top-right corner and select **Import from URL** using:
   `https://raw.githubusercontent.com/louis9696-dot/url-to-markdown-api-examples/refs/heads/main/n8n-workflow.json`
   *(Or download `n8n-workflow.json` and use **Import from File**.)*
3. Open the **URL to Markdown** node and replace `YOUR_RAPIDAPI_KEY` with your actual RapidAPI key.

**Built-in Safeguards & Tips:**
- The template comes preconfigured with `timeout: 60000`, `batchInterval: 1000`, and `retryOnFail` (`maxTries: 3`, `waitBetweenTries: 2000`) to handle JS rendering delays and transient `429`/`502` responses.
- When batch-processing mixed URLs (which may include PDFs, images, or dead links), open the node's **Settings** tab and enable **Continue (using error output)** so `415` errors or empty results (`char_count: 0`) are routed cleanly without stopping the entire workflow.
