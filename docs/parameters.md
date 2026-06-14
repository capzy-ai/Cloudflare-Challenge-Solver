# Parameters reference — Cloudflare Challenge

Every field you can pass to `POST /createTask` for this task type.

## Envelope

```json
{
  "clientKey": "capzy_xxxxxxxxxxxxxxxxxxxxxxxx",
  "task": { ... }
}
```

| Field        | Required | Notes                                                       |
|--------------|:--------:|-------------------------------------------------------------|
| `clientKey`  | yes      | Your Capzy API key. Starts with `capzy_`. Find it at [capzy.ai/dashboard/api-keys](https://capzy.ai/dashboard/api-keys). |
| `task`       | yes      | The task object — see below.                                |

## Task object

### Required + optional fields

| Field | Type | Required | Notes |
|-------|------|:--------:|-------|
| `type` | `string` | yes | AntiCloudflareTask (the only supported variant — cf_clearance is IP-bound, so there is no ProxyLess form). |
| `websiteURL` | `string` | yes | Full URL of the page showing the Cloudflare challenge. |
| `userAgent` | `string` | no | Chrome User-Agent to pin during the solve (must contain 'Chrome/', not 'HeadlessChrome'). If omitted we return whatever UA the browser used — match it on replay. |
| `html` | `string` | no | Optional: the 403 'Just a moment...' HTML body you received. Helps detect Managed vs Under-Attack tier and can speed up edge cases. |


## Response

### `POST /createTask` success

```json
{
  "errorId": 0,
  "taskId":  "12345"
}
```

### `POST /getTaskResult` while processing

```json
{
  "errorId": 0,
  "status":  "processing"
}
```

### `POST /getTaskResult` when ready

```json
{
  "errorId":  0,
  "status":   "ready",
  "solution": { ... }
}
```

The `solution` object contains:

| Field | Type | Notes |
|-------|------|-------|
| `token` | `string` | The cf_clearance cookie value — set it as the cf_clearance cookie on the target domain. |
| `cf_clearance` | `string` | Alias for token (same value). |
| `cookies` | `object` | All target-domain cookies issued during the solve, as {name: value}. Set these alongside cf_clearance for best compatibility. |
| `userAgent` | `string` | The exact User-Agent the solver used. You MUST replay with this UA — any mismatch invalidates the cookie. |

### How to use the solution

Set Cookie: cf_clearance=<value> (plus the other returned cookies) on your HTTP client, reuse the returned User-Agent, and replay through the SAME proxy you supplied at solve time — the cookie is IP-bound. Use a Chrome-compatible TLS stack (curl_cffi / tls-client / a real browser); default urllib/requests TLS gets rejected. The cookie lasts ~30 minutes.

### Error

```json
{
  "errorId":          1,
  "errorCode":        "ERROR_KEY_DOES_NOT_EXIST",
  "errorDescription": "Invalid API key"
}
```

`errorId` is `0` on success, `1` on any error. The `errorCode` is the
stable machine-readable identifier. Common codes:

- `ERROR_KEY_DOES_NOT_EXIST` — bad API key
- `ERROR_NO_BALANCE` — account balance below the cost of this task
- `ERROR_INVALID_PARAMS` — missing required field or malformed value
- `ERROR_MAX_TASKS_REACHED` — concurrent in-flight cap reached (default 30)
- `ERROR_RATE_LIMITED` — too many createTask calls per second
- `ERROR_TIMEOUT` — solve took longer than the cap (auto-refunded)
- `ERROR_CAPTCHA_UNSOLVABLE` — solver gave up (auto-refunded)

## Naming conventions

Field names are camelCase on the wire (`websiteURL`, `websiteKey`,
`proxyAddress`). Stick to that exactly when you build the JSON.
