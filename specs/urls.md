---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://www.agent37.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://www.agent37.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Instance and preview URLs

> Reach the software running inside an instance over HTTPS, at instance and preview URLs you can derive from the instance id.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/urls.md and follow it.
I want to open something running on my instance in my browser.
Ask me which instance. Ask me which port, then mint a signed URL for it.
Done when you give me a link that opens it.
My key is in AGENT37_API_KEY.
```

Every instance with a default port is reachable at `https://{instanceId}.agent37.app`. The instance id is the DNS label, so instance `ab12cd34ef` lives at `https://ab12cd34ef.agent37.app`: you can construct the URL from the id alone, with no lookup step.

An instance needs no public IP address. Every port it listens on has its own HTTPS URL, and the platform edge checks your key. A [signed URL](#browser-access-with-signed-urls) opens a port in a browser, a [public port](https://www.agent37.com/docs/agents-api/public-ports.md) serves one of your own ports without any key, and a [custom domain](https://www.agent37.com/docs/agents-api/domains.md) serves all of them under your own domain. [SSH](https://www.agent37.com/docs/agents-api/ssh.md) takes the same path: the stream travels over a WebSocket to the instance's SSH port.

> [!NOTE]
>
> Instance and preview URLs reach the software listening inside your sandbox. Agent templates expose the Agent API on their default port; your own services expose their own routes. Authenticate with the same `sk_live_` key as the Sandbox API, sent as the `X-Agent37-Key` header. See [Core concepts](https://www.agent37.com/docs/agents-api/concepts.md).

## Every port has a URL

Nothing is declared and nothing is looked up; both URL forms are derivable from the instance id alone:

* **Instance URL**: `https://{instanceId}.agent37.app`, the bare id. It routes to the template's [`default_port`](https://www.agent37.com/docs/agents-api/templates#register-a-workspace-template) (`3737`, the gateway, unless the template says otherwise), and it is the `url` field on every instance object.
* **Preview URL**: `https://{instanceId}-{port}.agent37.app`, for **any** port, no registration needed. Preview URLs serve your own services plus the agent's built-in dashboard, terminal, and file browser.

A port nothing listens on answers with a transport error (`502`) rather than a `404`: the URL always routes; whether something serves is up to the instance.

You can also serve these on your own domain: register a [custom domain](https://www.agent37.com/docs/agents-api/domains.md) and every URL here (the instance URL, preview URLs, and every public-port hostname) is mirrored at `{label}.yourdomain.com` with the same authentication.

### What `agent37-base` serves

| Port | URL | Serves |
| - | - | - |
| `7681` | `https://ab12cd34ef-7681.agent37.app` | A shell in the container (browser) |

The default template runs no agent and has no default port, so the bare instance URL has nothing behind it. Whatever you run gets its own preview URL on its port.

### What `agent37-hermes` serves

| Port | URL | Serves |
| - | - | - |
| `3737` | `https://ab12cd34ef.agent37.app` (default) | The gateway: [chat](https://www.agent37.com/docs/agents-api/chat.md) at `/v1/responses`, plus sessions, [files](https://www.agent37.com/docs/agents-api/files.md), models, health |
| `9119` | `https://ab12cd34ef-9119.agent37.app` | Hermes dashboard (browser) |
| `7681` | `https://ab12cd34ef-7681.agent37.app` | A shell in the container (browser) |
| `8080` | `https://ab12cd34ef-8080.agent37.app` | File browser for the workspace (browser) |

So on `agent37-hermes`, chat is just the bare URL plus a path: `POST https://ab12cd34ef.agent37.app/v1/responses`. The dashboard, terminal, and file browser live on preview URLs; mint a [signed URL](#browser-access-with-signed-urls) to open one in a browser.

### What `agent37-openclaw` serves

| Port | URL | Serves |
| - | - | - |
| `3737` | `https://ab12cd34ef.agent37.app` (default) | The gateway: [chat](https://www.agent37.com/docs/agents-api/chat.md) at `/v1/responses`, plus sessions, [files](https://www.agent37.com/docs/agents-api/files.md), models, health |
| `18789` | `https://ab12cd34ef-18789.agent37.app` | OpenClaw dashboard, its Control UI (browser) |
| `7681` | `https://ab12cd34ef-7681.agent37.app` | A shell in the container (browser) |
| `8080` | `https://ab12cd34ef-8080.agent37.app` | File browser for the workspace (browser) |

Same shape as Hermes: chat is the bare URL plus a path, and the dashboard, terminal, and file browser sit on preview URLs. The dashboard here is OpenClaw's own Control UI, served on `18789` instead of Hermes's `9119`.

### What `agent37-claude-code` serves

| Port | URL | Serves |
| - | - | - |
| `3737` | `https://ab12cd34ef.agent37.app` (default) | The gateway: [chat](https://www.agent37.com/docs/agents-api/chat.md) at `/v1/responses`, plus sessions, [files](https://www.agent37.com/docs/agents-api/files.md), models, health |
| `7681` | `https://ab12cd34ef-7681.agent37.app` | A shell in the container (browser) |
| `8080` | `https://ab12cd34ef-8080.agent37.app` | File browser for the workspace (browser) |

The image is lean, with no browser and no desktop, so there is no dashboard port. The terminal on `7681` is where you run `claude auth login`; see [Host Claude Code](https://www.agent37.com/docs/agents-api/claude-code.md).

### What `agent37-codex` serves

| Port | URL | Serves |
| - | - | - |
| `3737` | `https://ab12cd34ef.agent37.app` (default) | The gateway: [chat](https://www.agent37.com/docs/agents-api/chat.md) at `/v1/responses`, plus sessions, [files](https://www.agent37.com/docs/agents-api/files.md), models, health |
| `7681` | `https://ab12cd34ef-7681.agent37.app` | A shell in the container (browser) |
| `8080` | `https://ab12cd34ef-8080.agent37.app` | File browser for the workspace (browser) |

The image is lean, with no browser and no desktop, so there is no dashboard port. The terminal on `7681` is where you run `codex login --device-auth`; see [Host Codex](https://www.agent37.com/docs/agents-api/codex.md).

### What `agent37-grok` serves

| Port | URL | Serves |
| - | - | - |
| `3737` | `https://ab12cd34ef.agent37.app` (default) | The gateway: [chat](https://www.agent37.com/docs/agents-api/chat.md) at `/v1/responses`, plus sessions, [files](https://www.agent37.com/docs/agents-api/files.md), models, health |
| `7681` | `https://ab12cd34ef-7681.agent37.app` | A shell in the container (browser) |
| `8080` | `https://ab12cd34ef-8080.agent37.app` | File browser for the workspace (browser) |

The image is lean, with no browser and no desktop, so there is no dashboard port. Grok reads `XAI_API_KEY` from the instance env, so there is usually nothing to log in to; see [Host Grok](https://www.agent37.com/docs/agents-api/grok.md).

### What `agent37-opencode` serves

| Port | URL | Serves |
| - | - | - |
| `3737` | `https://ab12cd34ef.agent37.app` (default) | The gateway: [chat](https://www.agent37.com/docs/agents-api/chat.md) at `/v1/responses`, plus sessions, [files](https://www.agent37.com/docs/agents-api/files.md), models, health |
| `7681` | `https://ab12cd34ef-7681.agent37.app` | A shell in the container (browser) |
| `8080` | `https://ab12cd34ef-8080.agent37.app` | File browser for the workspace (browser) |

The image is lean, with no browser and no desktop, so there is no dashboard port. OpenCode runs on the managed model out of the box, so there is nothing to log in to; see [Host OpenCode](https://www.agent37.com/docs/agents-api/opencode.md).

### What `agent37-pi` serves

| Port | URL | Serves |
| - | - | - |
| `3737` | `https://ab12cd34ef.agent37.app` (default) | The gateway: [chat](https://www.agent37.com/docs/agents-api/chat.md) at `/v1/responses`, plus sessions, [files](https://www.agent37.com/docs/agents-api/files.md), models, health |
| `7681` | `https://ab12cd34ef-7681.agent37.app` | A shell in the container (browser) |
| `8080` | `https://ab12cd34ef-8080.agent37.app` | File browser for the workspace (browser) |

The image is lean, with no browser and no desktop, so there is no dashboard port. Pi runs on the managed model out of the box, so there is nothing to log in to; the terminal is also where you run `/login` if you would rather use a Claude, ChatGPT or Copilot subscription. See [Host Pi](https://www.agent37.com/docs/agents-api/pi.md).

### What `agent37-n8n` serves

| Port | URL | Serves |
| - | - | - |
| `5678` | `https://ab12cd34ef.agent37.app` (default) and `https://n8n-ab12cd34ef.agent37.app` (public, no credential) | The n8n editor, webhooks (`/webhook/...`), and OAuth callbacks |

This template runs a web app, not an agent: there is no gateway, terminal, or file browser port, and no chat API. Every create mints the public port on `5678` with the fixed prefix `n8n`, so the public URL is the one to open in a browser; n8n's own login guards it. See [Host n8n](https://www.agent37.com/docs/agents-api/n8n.md).

## Authentication

A port accepts either credential, so you can reach the same port two ways:

* **API key header** (`X-Agent37-Key`) for API calls.
* **Signed URL** for handing a browser tab to a person.

There is a third option for callers that can't send either, webhooks most commonly: give the port its own permanent unauthenticated URL. See [Public ports](https://www.agent37.com/docs/agents-api/public-ports.md).

### API key header (programmatic)

Every request to an instance URL can carry the same workspace API key as the Sandbox API, sent raw in the `X-Agent37-Key` header:

```
X-Agent37-Key: sk_live_...
```

The platform edge authenticates the key, checks that the instance belongs to your workspace, and forwards the request to the instance's port. A request without a credential gets `401`; a key from another workspace gets `404`.

The edge removes `X-Agent37-Key`, and every other `X-Agent37-*` header, before forwarding, so your key never reaches the instance. `Authorization` is forwarded untouched, so software inside the instance can run its own Bearer authentication; the platform never forwards an `sk_live_` key into an instance. Earlier versions authenticated instance URLs with `Authorization: Bearer sk_live_...` instead; that form is deprecated, and works only for workspaces that were already using it. See [Migrating from `Authorization: Bearer`](#migrating-from-authorization-bearer).

The key travels in a header. To open a preview URL like the dashboard, terminal, or file browser in a browser, mint a signed URL instead.

### Browser access with signed URLs

A signed URL is a time-boxed link a browser can open with no header, usually a preview URL. Mint one for any exposed port on the Sandbox API:

```bash curl wrap theme={null}
curl -X POST \
  https://api.agent37.com/v1/instances/ab12cd34ef/signed-url \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{
    "port": 9119,
    "ttl_seconds": 3600
  }'
```

```python Python wrap theme={null}
import requests

response = requests.post(
    "https://api.agent37.com/v1/instances/ab12cd34ef/signed-url",
    headers={
        "Authorization": "Bearer sk_live_...",
        "Content-Type": "application/json"
    },
    json={
        "port": 9119,
        "ttl_seconds": 3600
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/signed-url",
  {
    method: "POST",
    headers: {
      "Authorization": "Bearer sk_live_...",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      "port": 9119,
      "ttl_seconds": 3600
    }),
  },
);
if (!response.ok) {
  throw new Error(await response.text());
}
console.log(await response.json());
```

```json response wrap theme={null}
{
  "url": "https://ab12cd34ef-9119.agent37.app/?a37_token=6a2b...e1f0",
  "domain_urls": [],
  "port": 9119,
  "expires_at": 1717999200
}
```

**url** `string`

The browser-openable URL. The first request promotes the token to a cookie that expires with it, so the page's own assets and WebSocket connections authenticate without it.

**domain\_urls** `string[]`

The same link on each of the workspace's active [custom domains](https://www.agent37.com/docs/agents-api/domains.md), oldest first. The token is bound to the label, not the host, so every entry works. Empty without one.

**port** `integer`

The port the URL routes to.

**expires\_at** `integer`

Unix seconds when the URL stops working. Mint a fresh one when it expires.

The instance must be running, sleeping, or waking (opening the link is exactly the kind of request that [wakes it](#sleeping-instances-wake-on-request), and a link minted mid-wake works once the wake completes); any `port` from 1 to 65535 mints, except `22022` and `22023`, the platform's [SSH](https://www.agent37.com/docs/agents-api/ssh.md) and dashboard terminal ports, which no credential-free URL can ever reach. An optional `ttl_seconds` sets how long the URL lives, default `3600` (one hour), clamped to `[60, 604800]` (one minute to seven days); pass a short value for a quick preview link, or the max to keep a terminal or dashboard tab open for a week. A missing or invalid port, or a `ttl_seconds` that is not a positive integer, returns `400`; an unknown or cross-workspace instance returns `404`.

The token rides in the `a37_token` query param. The edge consumes it (promoting it to the cookie) and strips it before forwarding, so it never reaches the instance and never collides with a query param your own app uses.

For user-facing browser access, mint the signed URL on demand and hand the link to the browser. The link is the only credential it carries, and it expires. Pick the shortest TTL your flow tolerates: a long-lived tab is worth seven days, a link in an email is not. If a link reaches the wrong person, [revoke it](#revoke-a-signed-url).

### Embed a preview in your own app

To show a port inside an `<iframe>` on your own site, add `embed: true` to the same call:

```bash curl wrap theme={null}
curl -X POST \
  https://api.agent37.com/v1/instances/ab12cd34ef/signed-url \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{
    "port": 3000,
    "ttl_seconds": 3600,
    "embed": true
  }'
```

```json response wrap theme={null}
{
  "url": "https://ab12cd34ef-3000-6a2b3c4d9f8e7d6c5b4a39281706f5e4d3c2b1a0.agent37.app/",
  "domain_urls": [],
  "port": 3000,
  "expires_at": 1717999200
}
```

Set `url` as the frame's `src`, with any path and query you need after the hostname. The token is part of the hostname, so every request the framed page makes carries it: its scripts, stylesheets, fetches, and the WebSocket a dev server uses for live reload. No cookie is involved, so a browser that blocks cookies in frames loads the preview all the same.

A default signed URL keeps its token in a cookie after the first request, and a browser does not send that cookie from a page framed by another site: the first page loads and every request after it gets `401`. Open a default link in its own tab, and frame an embed link.

Each embed link has its own hostname, so a browser treats each one as a separate site, and what the app saved in the browser under one link (its own cookies, local storage) is not there under the next. Mint one link per session with a `ttl_seconds` that covers it and no longer: the hostname is the credential, the framed page's own scripts can read it, and any other site the page calls with `fetch` is sent it as the request's origin. Images, scripts and links to other sites carry no `Referer`. Everything else matches the default link: any port except `22022`, the same `ttl_seconds` range, the same [revoke call](#revoke-a-signed-url), and a mirror on each custom domain in `domain_urls`. An `embed` that is not a boolean returns `400`.

### Revoke a signed URL

Stop a link before it expires by sending it back:

```bash curl wrap theme={null}
curl -X POST \
  https://api.agent37.com/v1/instances/ab12cd34ef/signed-url/revoke \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://ab12cd34ef-9119.agent37.app/?a37_token=6a2b...e1f0"
  }'
```

```python Python wrap theme={null}
import requests

response = requests.post(
    "https://api.agent37.com/v1/instances/ab12cd34ef/signed-url/revoke",
    headers={"Authorization": "Bearer sk_live_..."},
    json={"url": "https://ab12cd34ef-9119.agent37.app/?a37_token=6a2b...e1f0"},
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/signed-url/revoke",
  {
    method: "POST",
    headers: {
      "Authorization": "Bearer sk_live_...",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      "url": "https://ab12cd34ef-9119.agent37.app/?a37_token=6a2b...e1f0"
    }),
  },
);
if (!response.ok) {
  throw new Error(await response.text());
}
console.log(await response.json());
```

```json response wrap theme={null}
{ "revoked": true }
```

**url** `string` *required*

The signed URL to stop, default or embed. Send either `url` or any entry of `domain_urls`: they are the same link, and revoking one stops them all.

Revoking blocks new connections only. Within about a minute, every new request with the link gets `401`. Other links to the same port keep working. Two links minted in the same second for the same port, with the same `ttl_seconds` and `embed`, are the same URL, so revoking one stops both.

Closing the connections that are already open is up to you. A terminal, a desktop, or any other WebSocket or stream opened before the revoke keeps working until one side closes it. To cut everyone off:

1. Revoke the link.
2. Wait a minute, so a page that reconnects by itself cannot get back in.
3. [Restart](https://www.agent37.com/docs/agents-api/instances/restart.md) the instance. This closes every open connection, not only the ones from that link, and stops the programs running in it. Files on its disk are kept.

A `url` that is missing or is not a signed URL of this instance returns `400`; an unknown or cross-workspace instance returns `404`.

### Migrating from `Authorization: Bearer`

Earlier versions authenticated instance URLs with `Authorization: Bearer sk_live_...`. That form now works only for workspaces that were already sending it, and will eventually stop being accepted for them too, after an email. Any other workspace gets a `401` whose message names `X-Agent37-Key`. It is the same key either way, so there is nothing to rotate, nothing to mint, and nothing to change in the dashboard.

Rename the header on every request that targets an instance URL: the bare instance URL, preview URLs, and any [custom domain](https://www.agent37.com/docs/agents-api/domains.md) mirror of either.

```diff theme={null}
  curl https://ab12cd34ef.agent37.app/v1/responses \
-   -H "Authorization: Bearer sk_live_..." \
+   -H "X-Agent37-Key: sk_live_..." \
    -H "Content-Type: application/json" \
    -d '{ "input": "Research the top 3 EV makers, write a memo." }'
```

Leave the Sandbox API as it is. `https://api.agent37.com` keeps `Authorization: Bearer sk_live_...` and always will. One key, two planes: talking to us is `Authorization`, talking to your instance is `X-Agent37-Key`.

This is a straight swap, not a staged rollout: the old form keeps working until it is removed, so rename the header and ship. If a request does carry both, `X-Agent37-Key` is the one consulted, and an invalid value there is a `401` with no fallback to `Authorization`.

The reason for the change is that `Authorization` belongs to your software. With the platform out of that header, an app running inside your instance receives its caller's own `Bearer` untouched, including agent software that does its own token auth, such as the Hermes dashboard on `9119`. The single exception is the platform key itself: an `Authorization` value beginning with `Bearer sk_live_` is stripped at the edge and never enters an instance, on any path.

## Call an instance

Hit the bare URL directly. The gateway's health endpoint is a quick reachability check:

```bash curl wrap theme={null}
curl https://ab12cd34ef.agent37.app/v1/health \
  -H "X-Agent37-Key: sk_live_..."
```

```python python wrap theme={null}
import requests

r = requests.get(
    "https://ab12cd34ef.agent37.app/v1/health",
    headers={"X-Agent37-Key": "sk_live_..."},
)
print(r.json())
```

```javascript node wrap theme={null}
const res = await fetch("https://ab12cd34ef.agent37.app/v1/health", {
  headers: { "X-Agent37-Key": "sk_live_..." },
});
console.log(await res.json());
```

```json response wrap theme={null}
{ "ok": true, "agent": "hermes", "healthy": true, "hermes": true }
```

> [!NOTE]
>
> Use the gateway's `/v1/health` for this, not `/health`: the bare path `/health` is reserved by the platform edge, which answers `{ "ok": true }` itself, without authentication and without reaching your instance.

## Sleeping instances wake on request

An [auto-sleep](https://www.agent37.com/docs/agents-api/instance-auto-sleep.md) instance that has gone to sleep keeps every one of its URLs. A request to any of them wakes it transparently: the edge holds the request while the instance restores, then forwards it. Most wakes take under a second, and processes carry on where they stopped. On the rare occasion a wake boots fresh instead, processes and in-memory state from before the sleep are gone, files on disk are kept, and the instance's [`status_reason`](https://www.agent37.com/docs/agents-api/instances/object) reads `memory_not_restored`. No status polling, no retry logic; the response you get is the response to the request you sent. No response headers arrive until the wake completes, so give the client a first-byte timeout of at least three minutes.

A wake can be refused or fail, and those answers use the same flat error shape as the other [transport errors](https://www.agent37.com/docs/agents-api/errors.md#transport-errors):

| Code | HTTP | When |
| - | - | - |
| `instance_suspended` | 402 | The workspace balance is negative and the instance is suspended. No wake is attempted; top up and retry. See [Billing](https://www.agent37.com/docs/agents-api/billing.md#past-due-and-suspension). |
| `auto_wake_disabled` | 409 | The instance's [`auto_wake`](https://www.agent37.com/docs/agents-api/instance-auto-sleep#decide-what-wakes-an-instance) is `false`. No wake is attempted; wake it with `start`, `exec`, `update`, or `restart`. |
| `wake_timeout` | 503 | The wake did not complete within about 3 minutes. The instance keeps waking in the background; retry. |
| `wake_failed` | 503 | The wake failed. The instance stays `sleeping` and the next request tries again. |

## HTTP, SSE, and WebSocket

Plain HTTP requests, SSE streams, and WebSocket connections all pass end to end. [Streaming chat](https://www.agent37.com/docs/agents-api/streaming.md) with `stream: true` works on the bare URL, and the connection stays open until the server closes it after the terminal event. WebSocket upgrades pass through too: that is what the browser terminal uses for its interactive shell.

## Long requests

A request can take as long as it needs. The limit is on silence, not on total time: **15 minutes**, both before the response starts and between bytes once it has. An endpoint that sends nothing at all for that long is answered with `504 upstream_timeout`, and so is a response that stalls that long mid-body. The work itself keeps running inside the instance.

So an install, a migration or a large `git push` behind an instance URL needs no streaming and no job queue: do the work, answer when it is done. For work that can run past 15 minutes, send the response headers first and keep something moving, a heartbeat line or an SSE stream: every byte restarts the clock, so a stream that keeps talking has no ceiling of its own.

One interaction to watch with [auto-sleep](https://www.agent37.com/docs/agents-api/instance-auto-sleep.md): idle is measured in bytes moved, so an instance whose `idle_timeout_seconds` is shorter than its own slowest call can be checkpointed while that call is still running. Keep the idle timeout at or above the longest request you expect. The default, 900 seconds, matches the 15-minute ceiling.

## Private sandboxes

A [template](https://www.agent37.com/docs/agents-api/templates.md) whose image listens on nothing still runs fine: no port is ever waited on at boot, so every URL simply answers a transport error because nothing serves. Drive the instance from the Sandbox API with [exec](https://www.agent37.com/docs/agents-api/exec.md), which runs shell commands inside it without touching any port.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.