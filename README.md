# Flask Tracker

*A cross-platform download page with built-in analytics*

A small Flask web app that detects a visitor's operating system and shows
the matching download button — the same pattern used by real download
pages like VS Code, Zoom, or Slack. Includes lightweight SQLite-backed
download analytics.

## Features

- **Automatic OS detection** — reads the browser's `User-Agent` header to
  detect Windows, macOS, or Linux, and highlights the right download button
- **Fallback options** — other platforms are still available as secondary
  links, in case detection guesses wrong
- **Download analytics** — every download click is logged to a local
  SQLite database (`downloads.db`), with a `/stats` dashboard to view
  totals per platform
- **JSON API** — `/api/stats` returns the same analytics as JSON, useful
  for building a chart or external dashboard later

## Project structure

```
download-page/
├── app.py                # Basic version (no analytics)
├── app_with_stats.py      # Full version with SQLite tracking
└── downloads.db            # Created automatically on first run
```

## Setup

```bash
pip install flask --break-system-packages
python3 app_with_stats.py
```

Then open:
- `http://127.0.0.1:5000` — the download page
- `http://127.0.0.1:5000/stats` — download stats dashboard
- `http://127.0.0.1:5000/api/stats` — stats as JSON

## How OS detection works

The app reads the `User-Agent` string sent by every browser on every
request and checks it for OS-identifying keywords (`windows`, `macintosh`,
`linux`, etc.). This is a standard, well-established technique — no
special permissions or client-side code required.

```python
def detect_os(user_agent: str) -> str:
    ua = user_agent.lower()
    if "windows" in ua:
        return "windows"
    elif "macintosh" in ua or "mac os" in ua:
        return "mac"
    elif "linux" in ua:
        return "linux"
    return "unknown"
```

## Extending this project

Ideas for taking this further:

- **Serve real installer files** — replace the placeholder `/download/<platform>`
  route with `send_from_directory()` or a redirect to your actual release
  URLs (GitHub Releases, S3, a CDN)
- **Version tracking** — add a version number and changelog section
- **Chart the stats** — use the `/api/stats` JSON endpoint with Chart.js
  or Recharts to visualize downloads over time
- **Deploy it publicly** — host on a platform like Render, Railway, or
  Fly.io with a real domain and HTTPS, rather than running locally

## Notes on the analytics

IP addresses are hashed before being stored, rather than saved raw — a
basic privacy-conscious pattern worth keeping if you extend this into a
real product.

## License

Use freely for learning, portfolios, or as a starting point for your own
download page.
