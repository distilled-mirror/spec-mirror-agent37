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

# Public ports

> Give one port of an instance a permanent, unauthenticated HTTPS URL for webhooks, embeds, and anything else that can't send an API key.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/public-ports.md and follow it.
I want a permanent public URL for one port of my instance, so a webhook or an embed can reach it without a key.
Ask me which instance. Ask me which port. Anyone with the URL can reach it, so tell me if the program on it has no login of its own.
Done when the URL answers with no key.
My key is in AGENT37_API_KEY.
```

Every instance URL normally demands a credential: an `X-Agent37-Key` header for API calls, a [signed URL](https://www.agent37.com/docs/agents-api/urls.md#browser-access-with-signed-urls) for a browser. A **public port** is the third option: an HTTPS URL for one port of one instance that anyone can reach with no credential at all, and that keeps working until you delete it.

The canonical use is webhooks. An external service (a telephony provider, a payment processor, a Git host) needs a permanent URL it can POST to, and it will never attach your `sk_live_` key. Signed URLs expire, so they are wrong for a webhook registration; a public port is exactly right.

Anyone who has the URL reaches the port. Put your app's own authentication in front of anything sensitive. Hermes, for example, rejects webhook deliveries without a valid subscription signature: the public URL supplies reachability, not trust.

Agent templates come with one. Every `agent37-hermes` and `agent37-openclaw` instance is created with a public port on `8443`, labelled `telegram`, and the container sees it as `TELEGRAM_WEBHOOK_URL` alongside a `TELEGRAM_WEBHOOK_SECRET`. A Telegram bot connected to the agent therefore receives messages by webhook rather than by polling, so Telegram can wake an instance that sleeps when idle. Declare `8443` yourself in `public_ports` to choose the hostname, or set your own `TELEGRAM_WEBHOOK_URL` in `env` to override it.

## Create one

Declare public ports when you [create the instance](https://www.agent37.com/docs/agents-api/instances/create.md), or add one to a running instance:

```bash curl wrap theme={null}
curl -X POST \
  https://api.agent37.com/v1/instances/ab12cd34ef/public-ports \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{
    "port": 8644,
    "prefix": "webhooks",
    "label": "Hermes webhooks"
  }'
```

```python Python wrap theme={null}
import requests

response = requests.post(
    "https://api.agent37.com/v1/instances/ab12cd34ef/public-ports",
    headers={
        "Authorization": "Bearer sk_live_...",
        "Content-Type": "application/json"
    },
    json={
        "port": 8644,
        "prefix": "webhooks",
        "label": "Hermes webhooks"
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/public-ports",
  {
    method: "POST",
    headers: {
      "Authorization": "Bearer sk_live_...",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      "port": 8644,
      "prefix": "webhooks",
      "label": "Hermes webhooks"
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
  "port": 8644,
  "url": "https://webhooks-ab12cd34ef.agent37.app",
  "domain_urls": [],
  "prefix": "webhooks",
  "label": "Hermes webhooks",
  "created": 1751928000
}
```

**port** `integer`

The container port the URL routes to.

**url** `string`

The public HTTPS URL. With no `prefix`, the hostname is a server-minted 20-character random slug: unguessable, so the URL itself is the only credential. Treat it like one: it leaks the way any URL leaks (Referer headers, browser history, logs).

**domain\_urls** `string[]`

The same URL mirrored under each of your workspace's active [custom domains](https://www.agent37.com/docs/agents-api/domains.md); empty until a domain is active.

**prefix** `string | null`

Echoes the prefix you chose, or `null` for a slug URL.

**label** `string | null`

A display name for the link, set with an optional `label` on create (up to 64 characters). Purely cosmetic: it appears in listings and the dashboard, and never affects the URL.

**created** `integer`

Unix seconds when the entry was created.

The entries also ride on every instance read as `public_ports`, and `GET /v1/instances/{id}/public-ports` lists them on their own.

```bash curl wrap theme={null}
curl -X GET \
  https://api.agent37.com/v1/instances/ab12cd34ef/public-ports \
  -H "Authorization: Bearer sk_live_..."
```

```python Python wrap theme={null}
import requests

response = requests.get(
    "https://api.agent37.com/v1/instances/ab12cd34ef/public-ports",
    headers={
        "Authorization": "Bearer sk_live_..."
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/public-ports",
  {
    method: "GET",
    headers: {
      "Authorization": "Bearer sk_live_..."
    },
  },
);
if (!response.ok) {
  throw new Error(await response.text());
}
console.log(await response.json());
```

You can serve these on your own domain too: register a [custom domain](https://www.agent37.com/docs/agents-api/domains.md) and every public-port hostname is mirrored, still credential-free, at `{hostname}.yourdomain.com`. Once a domain is active, each entry's `domain_urls` field lists the mirrored URLs.

## Named URLs with `prefix`

Pass a `prefix` to get a deterministic hostname instead of a random slug:

```json request wrap theme={null}
{ "port": 3000, "prefix": "crm" }
```

```json response wrap theme={null}
{
  "port": 3000,
  "url": "https://crm-ab12cd34ef.agent37.app",
  "domain_urls": [],
  "prefix": "crm",
  "label": null,
  "created": 1751928000
}
```

The hostname is `{prefix}-{instanceId}`: readable, stable across delete and re-create, and **guessable by design**. Anyone who knows your instance id can derive it, so a prefix URL is for things that are meant to be found. The instance-id suffix is the namespace, so prefixes never collide across instances and nobody can squat a bare name. A prefix is 1–30 lowercase letters, digits, or hyphens, with no leading or trailing hyphen.

## Delete (revoke)

```bash curl wrap theme={null}
curl -X DELETE \
  https://api.agent37.com/v1/instances/ab12cd34ef/public-ports/8644 \
  -H "Authorization: Bearer sk_live_..."
```

```python Python wrap theme={null}
import requests

response = requests.delete(
    "https://api.agent37.com/v1/instances/ab12cd34ef/public-ports/8644",
    headers={
        "Authorization": "Bearer sk_live_..."
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/public-ports/8644",
  {
    method: "DELETE",
    headers: {
      "Authorization": "Bearer sk_live_..."
    },
  },
);
if (!response.ok) {
  throw new Error(await response.text());
}
console.log(await response.json());
```

```json response wrap theme={null}
{ "port": 8644, "deleted": true }
```

Revocation propagates to the edge in seconds. The delete acts once; repeating it returns `404`. To **rotate** a leaked slug URL, delete the entry and re-create it; the new entry gets a fresh slug. (A prefix entry re-created with the same prefix comes back at the same hostname; that stability is the point of a prefix.)

## Recipe: Hermes webhooks

Hermes listens on port `8644` and authenticates deliveries with a per-subscription secret. Create a named public port such as `{ "port": 8644, "prefix": "webhooks" }`, then replace the `http://localhost:8644` origin that Hermes shows with the returned Agent37 `url`. Keep Hermes's `/webhooks/<subscription-name>` path.

See [Hermes webhooks](https://www.agent37.com/docs/agents-api/hermes-webhooks.md) for the short Agent37 setup.

## Rules and limits

* **One URL per port**, at most 50 public ports per instance. Creating a second entry for the same port returns `409 public_port_exists` (delete first to rotate).
* **Only `22022` and `22023` can't be made public.** They are the platform's own: [SSH](https://www.agent37.com/docs/agents-api/ssh.md), and the terminal the dashboard opens. A URL with no credential on either would be a root shell, so both are rejected with `400`; SSH takes an authenticated tunnel and nothing else. Every other port is yours, including the ones a system template's own runtime serves (`3737` gateway, `9119`, `7681` terminal, `8080` file browser, `6080` desktop): publishing one is your call to make on your own instance. Be deliberate about it. A public URL carries no credential, so a gateway or terminal behind one is open to anyone holding the link.
* Public traffic is ordinary instance traffic: no separate meter, billed to the workspace like any other request.
* A request to a public URL [wakes a sleeping instance](https://www.agent37.com/docs/agents-api/urls.md#sleeping-instances-wake-on-request), which for a webhook endpoint is the feature working. With [`auto_wake`](https://www.agent37.com/docs/agents-api/instance-auto-sleep#decide-what-wakes-an-instance) set to `false` it returns `409 auto_wake_disabled` instead and the instance stays asleep. A delivery to a sleeping instance is held until the wake completes, so a sender with a short timeout records that delivery as a failure and retries on its own schedule. The flip side: any traffic to the URL keeps an [auto-sleep](https://www.agent37.com/docs/agents-api/instance-auto-sleep.md) instance awake, so a scraped or polled public URL keeps the compute meter running. If that happens, delete the entry.
* While the instance is stopped or suspended, the URL answers `503 { "error": "unavailable" }`, so visitors never see your billing state.
* Public ports and [signed URLs](https://www.agent37.com/docs/agents-api/urls.md#browser-access-with-signed-urls) are orthogonal: deleting a public port does not invalidate signed URLs for that port, and vice versa.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.