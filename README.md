<div align="center">

<img src="https://capzy.ai/capzy-icon.png" alt="Capzy" width="96" />

# Cloudflare Challenge Captcha Solver

**Bypass Cloudflare's full-page 'Just a moment...' interstitial. Returns the cf_clearance cookie.**

[![Solve cost](https://img.shields.io/badge/from-%240.001%20%2F%20solve-%23ff5d2a)](https://capzy.ai/solvers)
[![Speed](https://img.shields.io/badge/avg%20solve-~10%20seconds-%2322c55e)](https://capzy.ai/solvers/cloudflare-challenge)
[![Uptime](https://img.shields.io/badge/uptime-99.9%25-%2322c55e)](https://capzy.ai/status)
[![License: MIT](https://img.shields.io/badge/license-MIT-%23ff5d2a)](LICENSE)

[Live Demo](https://capzy.ai/solvers/cloudflare-challenge/demo) ·
[Get Free $0.10 Credit](https://capzy.ai/auth/register) ·
[Dashboard](https://capzy.ai/dashboard) ·
[Full Docs](https://capzy.ai/docs) ·
[Pricing](https://capzy.ai/solvers)

</div>

---

## What this repo is

Copy-pasteable examples for solving **Cloudflare Challenge** through the
[Capzy](https://capzy.ai) HTTP API — no SDK required. Pure curl, Python,
and Node.js using the raw API. Easy to read, easy to port, easy to audit.

## What is Cloudflare Challenge?

Cloudflare Challenge is the full-page block ('Just a moment...', 'Checking your browser before accessing', 'Attention Required!') that gates an entire site when Cloudflare's bot layer wants your IP to prove it's a real browser. Unlike Turnstile (a widget that returns a token), this produces a `cf_clearance` cookie that's valid ~30 minutes and cryptographically bound to the solving IP. Capzy returns the cookie plus the exact User-Agent used.

## Why Capzy

- **From $0.001 per solve.** Flat pricing — no tiers, no retainer, no monthly minimum.
- **~10 seconds average solve.** Production-grade speed.
- **Drop-in compatible.** `createTask` / `getTaskResult` protocol. If your code already speaks the standard solver shape, swap the host to `https://api.capzy.ai`.
- **$0.10 in real credits on sign-up.** No card. 100 free test solves.

## Pricing

| Task type | When to use | Cost / solve |
|-----------|-------------|-------------:|
| `AntiCloudflareTask` | You supply the proxy (required — IP-bound) | **$0.001**   |

For consistency across the target site, use the proxy variant with the
**same proxy your session is already running through** — the solver
mints the token from that IP, so when you submit it back through the
same proxy everything looks consistent.

## 60-second quickstart

```bash
# 1. Sign up — gets you $0.10 in free credits (100 solves)
open https://capzy.ai/auth/register

# 2. Copy your API key from the dashboard
#    https://capzy.ai/dashboard/api-keys

# 3. Run any example
export CAPZY_KEY="capzy_..."
bash examples/curl/basic.sh
```

Minimal Python:

```python
import requests, time

KEY = "capzy_xxxxxxxxxxxxxxxxxxxxxxxx"

# 1) Create the task
created = requests.post("https://api.capzy.ai/createTask", json={
    "clientKey": KEY,
    "task": {
        "type": "AntiCloudflareTask",
        "websiteURL": "https://example.com/"
    },
}).json()
task_id = created["taskId"]

# 2) Poll until ready
while True:
    result = requests.post("https://api.capzy.ai/getTaskResult", json={
        "clientKey": KEY, "taskId": task_id,
    }).json()
    if result["status"] == "ready":
        break
    time.sleep(2)

print(result["solution"])
```

That's the whole protocol. The rest of this repo is just that, in every
language we could think of.

## Pick your language

| Language        | Example                                       |
|-----------------|-----------------------------------------------|
| **curl / bash** | [`examples/curl/basic.sh`](examples/curl/basic.sh)    |
| **Python**      | [`examples/python/basic.py`](examples/python/basic.py) |
| **Node.js**     | [`examples/nodejs/basic.js`](examples/nodejs/basic.js) |

See [`examples/README.md`](examples/README.md) for setup details.

## Request envelope

```json
{
  "clientKey": "capzy_xxxxxxxxxxxxxxxxxxxxxxxx",
  "task": {
    "type": "AntiCloudflareTask",
    "websiteURL": "https://example.com/"
  }
}
```

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `type` | `string` | yes | AntiCloudflareTask (the only supported variant — cf_clearance is IP-bound, so there is no ProxyLess form). |
| `websiteURL` | `string` | yes | Full URL of the page showing the Cloudflare challenge. |
| `userAgent` | `string` | no | Chrome User-Agent to pin during the solve (must contain 'Chrome/', not 'HeadlessChrome'). If omitted we return whatever UA the browser used — match it on replay. |
| `html` | `string` | no | Optional: the 403 'Just a moment...' HTML body you received. Helps detect Managed vs Under-Attack tier and can speed up edge cases. |
| `proxyType` | `string` | no  | http | https | socks4 | socks5 (only for `AntiCloudflareTask`) |
| `proxyAddress` | `string` | no  | IP or hostname of your proxy (only for `AntiCloudflareTask`) |
| `proxyPort` | `integer` | no  | Port number of your proxy (only for `AntiCloudflareTask`) |
| `proxyLogin` | `string` | no  | Optional — omit if your proxy doesn't require auth (only for `AntiCloudflareTask`) |
| `proxyPassword` | `string` | no  | Optional — omit if your proxy doesn't require auth (only for `AntiCloudflareTask`) |

Full reference in [`docs/parameters.md`](docs/parameters.md).

## Response shape

When the task is ready (`status: "ready"`), `solution` contains:

| Field | Type | Notes |
|-------|------|-------|
| `token` | `string` | The cf_clearance cookie value — set it as the cf_clearance cookie on the target domain. |
| `cf_clearance` | `string` | Alias for token (same value). |
| `cookies` | `object` | All target-domain cookies issued during the solve, as {name: value}. Set these alongside cf_clearance for best compatibility. |
| `userAgent` | `string` | The exact User-Agent the solver used. You MUST replay with this UA — any mismatch invalidates the cookie. |

### How to use the result

Set Cookie: cf_clearance=<value> (plus the other returned cookies) on your HTTP client, reuse the returned User-Agent, and replay through the SAME proxy you supplied at solve time — the cookie is IP-bound. Use a Chrome-compatible TLS stack (curl_cffi / tls-client / a real browser); default urllib/requests TLS gets rejected. The cookie lasts ~30 minutes.

## Features

- Your static / sticky proxy required (cf_clearance is IP-bound)
- Returns cf_clearance + matching User-Agent + all session cookies
- Handles hybrid challenge pages with embedded Turnstile
- Works on Cloudflare's strictest Challenge variants
- Cookie valid ~30 minutes on the solving IP

## FAQ

**Why is there no ProxyLess variant?** cf_clearance is cryptographically tied to the IP that solved the challenge. A cookie earned on our pool IP is useless from yours. So Cloudflare Challenge only ships proxy-required — supply a static / sticky proxy and we mint the cookie on that IP. (AntiCloudflareTaskProxyLess is permanently disabled and returns ERROR_PROXY_REQUIRED.)

**What's the difference between this and Turnstile?** Turnstile is a widget inside a form that returns a one-time token. Cloudflare Challenge is a full-page block that gates the whole site and returns a cf_clearance cookie. Some sites use both — solve Turnstile for the form token, Cloudflare Challenge for the page block.

**Will the cookie work with requests / httpx / fetch?** Not reliably — Cloudflare inspects the TLS (JA3) fingerprint and rejects clients that don't match a real Chrome handshake. Use curl_cffi (JA3 impersonation), tls-client, or a headless browser for the replay.

**Can I reuse one cf_clearance across many requests?** Yes, for ~30 minutes, as long as every request uses the same IP, User-Agent, and TLS fingerprint. After that Cloudflare re-challenges — re-solve.

## What you'll need

- A Capzy API key — [sign up](https://capzy.ai/auth/register) (free, $0.10 credit).
- Network access to `https://api.capzy.ai`.

## Other captcha types

Capzy solves 25+ captcha types. Full catalog at
[capzy.ai/solvers](https://capzy.ai/solvers). Each type has its own
solver repo on [github.com/capzy-ai](https://github.com/capzy-ai).

## The Capzy platform

Capzy is web access infrastructure for modern automation. Beyond captcha solving:

| Product | What it does |
|---------|--------------|
| **[Solver API](https://capzy.ai/solvers)** | Solve 25+ captcha types through one HTTP API. |
| **[Cloud Browser](https://capzy.ai/browser)** | Real remote Chrome over CDP / WebSocket, billed per GB. |
| **[Fingerprint API](https://capzy.ai/fingerprints)** | Coherent, authentic browser fingerprints on demand. |
| **[Proxies API](https://capzy.ai/proxies)** | Global proxy egress with simple per-GB pricing. |
| **[Web Scraper API](https://capzy.ai/web-scraper)** | Fetch, render, bypass anti-bot, and extract in one call. |

One API key and one wallet balance across every product.

## Keywords

`cloudflare challenge solver`, `cloudflare challenge captcha solver`, `cloudflare challenge bypass`, `cloudflare challenge api`, `solve cloudflare challenge`, `cloudflare challenge solving service`, `captcha solver`, `captcha solving api`, `automated captcha solver`, `captcha bypass api`

## License

[MIT](LICENSE).

---

<div align="center">

**[Sign up for free credits →](https://capzy.ai/auth/register)**

Built by [Capzy](https://capzy.ai). Issues + PRs welcome.

</div>
