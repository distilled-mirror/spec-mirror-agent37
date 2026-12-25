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

# App integrations

> Connect Gmail, Slack, Notion, and 250+ other apps to an instance over the Sandbox API: managed Composio, one entity per instance, OAuth handled for you.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/integrations.md and follow it.
I want the agent on my instance to use one of my apps, such as Gmail or Slack.
Ask me which instance. Ask me which app, then give me the link to approve it.
Done when the app shows as connected.
My key is in AGENT37_API_KEY.
```

Every instance ships with managed [Composio](https://composio.dev) credentials, so the agent can call real apps (Gmail, Slack, Notion, GitHub, Google Calendar, and hundreds more) without you wiring up OAuth or holding any provider tokens. The agent can connect apps in conversation, but you can also drive the whole flow over the Sandbox API: browse the catalog, start a connection, list what's connected, and disconnect.

These endpoints live under each instance and operate on that instance's own Composio entity.

Prefer to run integrations on **your own** Composio project, with your API key, your users' connected accounts, and your own metering? That's a different path: see [Use your own Composio](https://www.agent37.com/docs/agents-api/composio.md).

> [!NOTE]
>
> Browsing, connecting, listing, and disconnecting are **free**: they never debit the wallet or the budget. Only the agent's actual tool calls at runtime are metered, as managed Composio spend. See [Billing](#billing) below for the rate.

## The entity model

Each instance maps to exactly one Composio entity, derived from your workspace and the instance id. You never construct or pass it; every endpoint here resolves it from the path instance. The practical consequences:

* **Per-instance isolation.** Create one instance per end user (as in [Instances](https://www.agent37.com/docs/agents-api/instances.md)) and their connected accounts never leak across users.
* **Multiple accounts of the same app.** Connect the same toolkit more than once to attach, say, two Gmail accounts to one instance. Each call returns a distinct `connectedAccountId`; the agent chooses between them per tool call by `connected_account_id`.
* **Survives restarts and rolls.** Connections belong to the entity, not the running container, so they persist across stop/start and image updates.

## Endpoints

| Method | Path | Returns |
| - | - | - |
| `GET` | `/v1/instances/{id}/integrations/toolkits` | `200` a page of available apps |
| `POST` | `/v1/instances/{id}/integrations/connect` | `200` an authorization link |
| `GET` | `/v1/instances/{id}/integrations/connections` | `200` connected accounts |
| `DELETE` | `/v1/instances/{id}/integrations/connections/{connectedAccountId}` | `200` deletion confirmation |

All four require the `sk_live_` key, and the path instance must belong to your workspace; otherwise the call returns `404`.

## Browse the app catalog

`GET /v1/instances/{id}/integrations/toolkits` lists the apps you can connect, newest-relevant first, paginated by cursor.

**search** `string`

Filter the catalog by name or slug. Must be at least 3 characters; a shorter value returns `400`.

**limit** `integer` (default: 12)

Page size, clamped to `1`–`24`.

**cursor** `string`

The `nextCursor` from a previous page. Omit for the first page.

**items** `array`

The page of toolkits. Each carries `slug`, `name`, `description`, `logo`, `enabled`, `isNoAuth`, and `authSchemes`.

**nextCursor** `string | null`

Pass back as `cursor` to fetch the next page. `null` on the last page.

**totalItems** `integer`

Total matches for the query.

Replace `<nextCursor>` with a returned `nextCursor`; omit `cursor` for the first page.

```bash curl wrap theme={null}
curl -X GET \
  https://api.agent37.com/v1/instances/ab12cd34ef/integrations/toolkits \
  --url-query "search=gmail" \
  --url-query "limit=5" \
  --url-query "cursor=<nextCursor>" \
  -H "Authorization: Bearer sk_live_..."
```

```python Python wrap theme={null}
import requests

response = requests.get(
    "https://api.agent37.com/v1/instances/ab12cd34ef/integrations/toolkits",
    headers={
        "Authorization": "Bearer sk_live_..."
    },
    params={
        "search": "gmail",
        "limit": 5,
        "cursor": "<nextCursor>"
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const query = new URLSearchParams({
  "search": "gmail",
  "limit": "5",
  "cursor": "<nextCursor>"
});

const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/integrations/toolkits" + "?" + query,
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

```json response wrap theme={null}
{
  "items": [
    {
      "slug": "gmail",
      "name": "Gmail",
      "description": "Send, read, and search email.",
      "logo": "https://logos.composio.dev/api/gmail",
      "enabled": true,
      "isNoAuth": false,
      "authSchemes": ["OAUTH2"]
    }
  ],
  "nextCursor": null,
  "totalItems": 1
}
```

## Connect an app

`POST /v1/instances/{id}/integrations/connect` starts an OAuth connection for one toolkit and returns an authorization link. Open `redirectUrl` in a browser, grant access, and the connection becomes active for this instance's entity.

**toolkit** `string` *required*

The toolkit slug to connect, for example `gmail` (from the catalog's `slug`).

**callbackUrl** `string`

Where to send the user after they grant access. If present it **must** be an absolute `https://` URL (anything else returns `400`). Omit it to use Composio's hosted "you can close this window" page, with no callback needed.

The workspace's own Composio auth configs are applied automatically, so toolkits you've set up with custom OAuth credentials use them transparently.

**toolkit** `string`

The toolkit slug, echoed back.

**connectedAccountId** `string`

The id of the pending connected account. Becomes active once the user completes the link, and identifies this account in [connections](#list-connections) and at tool-call time.

**redirectUrl** `string`

The authorization URL to open in a browser.

```bash curl wrap theme={null}
curl -X POST \
  https://api.agent37.com/v1/instances/ab12cd34ef/integrations/connect \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{
    "toolkit": "gmail",
    "callbackUrl": "https://app.example.com/integrations/done"
  }'
```

```python Python wrap theme={null}
import requests

response = requests.post(
    "https://api.agent37.com/v1/instances/ab12cd34ef/integrations/connect",
    headers={
        "Authorization": "Bearer sk_live_...",
        "Content-Type": "application/json"
    },
    json={
        "toolkit": "gmail",
        "callbackUrl": "https://app.example.com/integrations/done"
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/integrations/connect",
  {
    method: "POST",
    headers: {
      "Authorization": "Bearer sk_live_...",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      "toolkit": "gmail",
      "callbackUrl": "https://app.example.com/integrations/done"
    }),
  },
);
if (!response.ok) {
  throw new Error(await response.text());
}
console.log(await response.json());
```

```python python wrap theme={null}
conn = requests.post(
    "https://api.agent37.com/v1/instances/ab12cd34ef/integrations/connect",
    headers={**H, "Content-Type": "application/json"},
    json={"toolkit": "gmail"},
).json()
# Send the user to conn["redirectUrl"].
```

```javascript node wrap theme={null}
const conn = await (await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/integrations/connect",
  {
    method: "POST",
    headers: { ...H, "Content-Type": "application/json" },
    body: JSON.stringify({ toolkit: "gmail" }),
  },
)).json();
```

```json response wrap theme={null}
{
  "toolkit": "gmail",
  "connectedAccountId": "ca_7f3a9b21",
  "redirectUrl": "https://backend.composio.dev/api/v3/.../authorize"
}
```

Pass a `callbackUrl` to return the user to your own app after they grant access:

```json wrap theme={null}
{ "toolkit": "gmail", "callbackUrl": "https://app.example.com/integrations/done" }
```

### Returning the user to your app

`callbackUrl` is where Composio sends the user once they grant access. Point it at a page in your own app to keep the flow seamless instead of leaving them on Composio's hosted page. Two things make the round-trip clean:

* **Carry your own context.** Add query params to the `callbackUrl` you pass, so the page they land on knows what just happened, for example `https://app.example.com/integrations/done?toolkit=gmail`. The user returns to your URL with those params intact; Composio doesn't add any of its own, so put everything you need to know there yourself.
* **Confirm it took.** Landing back on your page means the user finished the OAuth screens, not that the account is live. Verify by calling [`GET /v1/instances/{id}/integrations/connections`](#list-connections): match the `connectedAccountId` you got from `connect` and check its `status` is `ACTIVE`. A new connection can take a moment to settle, so poll briefly if it isn't active on the first read. If it ends `FAILED` or `EXPIRED`, its `statusReason` says why (for example the user clicked Cancel on the provider's screen, or didn't finish within 10 minutes), and a new `connect` call starts over.

### Multiple accounts of one app

Call `connect` again for the same toolkit to add a second account, say a second Gmail inbox. You get a fresh `connectedAccountId`, and both stay attached to the instance. The agent picks which to use per tool call via `connected_account_id`, so "send from my work address" and "send from my personal address" both work on one instance.

### When a toolkit needs your own credentials

Some toolkits have no managed OAuth app and require your own credentials. For those, `connect` returns `422`:

```json wrap theme={null}
{ "error": "custom_auth_required", "toolkit": "salesforce" }
```

Configure the toolkit's auth config for your workspace, then retry. If managed Composio isn't configured at all (or is temporarily unavailable), the call returns `503`.

## List connections

`GET /v1/instances/{id}/integrations/connections` returns the accounts connected to this instance. Pass `toolkit` to filter to one app.

**toolkit** `string`

Return only connections for this toolkit slug.

**connections** `array`

Composio connected-account objects, passed through as-is. Each carries `id`, `toolkitSlug`, `toolkitName`, `status`, `statusReason`, and the account's auth and timestamp metadata. `statusReason` is Composio's explanation when `status` is not `ACTIVE`, such as `"Authorization was denied at the provider (provider_error: access_denied)"` or `"Authorization was started but not completed within 10 minutes"`, and `null` otherwise. Because this is Composio's native shape, its fields follow Composio's naming and its timestamps are epoch **milliseconds** (not the Sandbox API's usual seconds).

```bash curl wrap theme={null}
curl -X GET \
  https://api.agent37.com/v1/instances/ab12cd34ef/integrations/connections \
  --url-query "toolkit=gmail" \
  -H "Authorization: Bearer sk_live_..."
```

```python Python wrap theme={null}
import requests

response = requests.get(
    "https://api.agent37.com/v1/instances/ab12cd34ef/integrations/connections",
    headers={
        "Authorization": "Bearer sk_live_..."
    },
    params={
        "toolkit": "gmail"
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const query = new URLSearchParams({
  "toolkit": "gmail"
});

const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/integrations/connections" + "?" + query,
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

```json response wrap theme={null}
{
  "connections": [
    {
      "id": "ca_7f3a9b21",
      "toolkitSlug": "gmail",
      "toolkitName": "Gmail",
      "status": "ACTIVE",
      "statusReason": null,
      "authConfigId": "ac_managed_gmail",
      "authScheme": "OAUTH2",
      "isDisabled": false,
      "createdAt": 1781222400000,
      "updatedAt": 1781222480000
    }
  ]
}
```

## Disconnect an app

`DELETE /v1/instances/{id}/integrations/connections/{connectedAccountId}` removes one connected account. The account must belong to this instance's entity, or the call returns `404`. After deletion the agent can no longer use that account; other accounts on the instance are untouched.

```bash curl wrap theme={null}
curl -X DELETE \
  https://api.agent37.com/v1/instances/ab12cd34ef/integrations/connections/ca_7f3a9b21 \
  -H "Authorization: Bearer sk_live_..."
```

```python Python wrap theme={null}
import requests

response = requests.delete(
    "https://api.agent37.com/v1/instances/ab12cd34ef/integrations/connections/ca_7f3a9b21",
    headers={
        "Authorization": "Bearer sk_live_..."
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef/integrations/connections/ca_7f3a9b21",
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
{ "id": "ca_7f3a9b21", "deleted": true }
```

## Billing

Managing integrations is free: nothing on this page debits the budget or the wallet. Only the agent actually calling a connected app at runtime is metered, at \$0.000114 per call (114 micros), drawn from the instance [budget](https://www.agent37.com/docs/agents-api/budgets.md) and the workspace wallet like any other managed service.

That spend shows up in `GET /v1/instances/{id}/usage` under `by_integration.composio`. See [Managed services & budgets](https://www.agent37.com/docs/agents-api/budgets.md) for the rate, the usage shape, and the `402` refusal that keeps the instance running when the budget or wallet can't cover a tool call.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.