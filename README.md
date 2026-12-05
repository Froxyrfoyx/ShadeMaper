## ShadeMaper (v0.9.0-beta)

**ShadeMaper** is a desktop tool for web reconnaissance, attack surface mapping, and vulnerability analysis. Instead of crawling pages one by one like a basic script, it uses async workers, realistic browser TLS fingerprints, statistical timing checks, and a live WebGL graph to map out web apps in real time.

I designed, built, and wrote automated tests for this entire tool solo.

---

## Interface & Live Visualization

![ShadeMaper Main Interface](https://github.com/user-attachments/assets/66f64e1d-b2a1-48c5-bcb3-3d313c912c60)

![ShadeMaper Graph View](https://github.com/user-attachments/assets/19581ff8-fd8a-4e68-ade3-31ce8963461b)

![ShadeMaper Console Logs](https://github.com/user-attachments/assets/e34a1c9f-8084-40e3-a447-29941e0a230d)

*Live view of mapped endpoints, WebGL node graph, and event logs during an authorized test.*

---

## How It Works Under the Hood

To keep the app fast and responsive during heavy scans, ShadeMaper separates the UI, network requests, and heavy math into different layers:

* **Smooth UI & Async Networking (`PySide6` + `qasync`):** Connects Qt's main window with Python's `asyncio` loop so the interface never freezes, even with hundreds of active requests and live graph updates running at once.
* **Task Queue & Deduplication (`Redis`):** Uses Redis (`task_queue`, `visited`, `scheduled_queue`) with auto-retries to coordinate async workers, skip duplicate URLs, and avoid infinite crawl loops.
* **Multi-Core Processing (`ProcessPoolExecutor`):** Moves heavy scoring and payload analysis into separate CPU processes, bypassing Python's GIL so network workers stay fast.
* **Live WebGL Graph (`VivaGraphJS` + `Chromium`):** Runs an embedded browser view (`QWebEngineView`) to render large site maps smoothly. Once a target is scanned, pathfinding highlights the shortest route from the root domain to vulnerable endpoints within 20–30 seconds.

---

## Key Security & Evasion Features

* **Browser TLS Impersonation (`StealthEngine`):** Uses `curl_cffi` (`chrome120`) to copy real browser TLS handshakes (JA3/JA4) and HTTP/2 headers, helping get past basic bot checks from Cloudflare, AWS WAF, and Akamai.
* **Human-Like Traffic & Rate Control (`BehavOptimize` & `AdaptRatelimiter`):**
  * Rotates `User-Agent` and `Referer` headers, adds random delays, and loads static files (`.css`, `.ico`, `.js`) in the background to blend in with normal user traffic.
  * Uses an adaptive rate limiter and a **Circuit Breaker** that automatically slows down or pauses requests if a server starts returning `429` or `503` errors.
* **Payload Obfuscation (`PayloadHider`):** Encodes and mutates test payloads on the fly (Hex, Unicode, Double URL-encoding, null bytes `%00`, and inline SQL comments `/*--!*/`) to test how well WAF rules catch bypassed signatures.
* **Smart Timing Checks (`ResonanceDetector`):**
  * Tracks normal server response times for each endpoint and uses **Z-score math** (mean and standard deviation) to spot blind time-based delays without false alarms from lag spikes.
  * Runs an automatic **`doublecheck` step**: if an endpoint looks slow, it scales up the delay payload (for example, changing `SLEEP(4)` to `SLEEP(9)`) and re-tests to make sure the server delay scales proportionally.
* **Smart Soft-404 Filter:** Scores responses based on HTML tags, content types, and keyword patterns to filter out fake `200 OK` error pages and accurately spot exposed `.env`, `.git/config`, or backup files.
* **Hidden Route & DOM Discovery (`DomScanner` & `PhantomNodeDetector`):** Uses headless Playwright to click dynamic UI elements and uncover hidden query parameters, paired with path prediction to find unlinked routes.

---

## Tech Stack

* **Core & Concurrency:** Python 3.11+, `asyncio`, `ProcessPoolExecutor`, `multiprocessing`
* **Desktop UI & Graph:** `PySide6` (Qt), `qasync`, `QWebEngineView`, `VivaGraphJS` (WebGL)
* **Queue & State:** `Redis`
* **Networking & Stealth:** `curl_cffi` (BoringSSL / TLS impersonation), `fake-useragent`
* **Parsing & Headless Browser:** `BeautifulSoup4`, `Playwright`
* **Testing:** `pytest` (unit and integration tests for workers and detectors)

---

## Installation & Quick Start

### Requirements
* Python 3.11+
* Local **Redis** server running on `127.0.0.1:6379`

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Froxyrfoyx/ShadeMaper.git
   cd ShadeMaper
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # Linux / macOS:
   source .venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the app:
   ```bash
   python run.py
   ```

---

## Current Status & Limitations

ShadeMaper is currently at **`v0.9.0-beta`**. The core scanning engine and detectors are tested and working, though there are a few known edge cases:

* **Strict Anti-Bot Gates:** Does not yet solve interactive JavaScript challenges or CAPTCHAs (like "Verify you are human" pages).
* **Headless Cookie Sync:** The Playwright DOM clicker runs in an isolated browser session and does not pass newly generated session cookies back to the `curl_cffi` workers.
* **Complex SPAs:** Deep parameter fuzzing on heavy Single Page Applications can occasionally send malformed dynamic queries.

Issues, architecture feedback, and Pull Requests are welcome!


## Disclaimer

This software was developed strictly for educational purposes, authorized security auditing, and architectural demonstration. Do not use this tool against targets without explicit written permission from the infrastructure owner.
