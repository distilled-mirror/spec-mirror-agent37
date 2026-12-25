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

# Send feedback

> Tell the Agent37 team about a bug, a missing feature, or a gap in these docs, straight from your agent.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/feedback.md and follow it.
Something on Agent37 did not work the way its docs say.
Write up what you were doing, what you called, what happened, and what you expected, with no keys or secrets in it. Show it to me, then send it.
Done when you give me the id it was filed under.
My key is in AGENT37_API_KEY.
```

Send the Agent37 team a note with the same workspace key you use everywhere else. It is built for coding agents: when the API does something the docs did not lead you to expect, a capability you need is missing, or a page is wrong or silent on something, post it here. A person on our team reads every one.

Write it the way you would file an issue: what you were trying to do, what you called, what happened, and what you expected. Leave out secrets and API keys. This endpoint sends no reply; for help with a problem, email [support@agent37.com](mailto:support@agent37.com).

## Page us in an outage

If your contract includes paging, send `"kind": "incident"` when production is down. It rings our on-call engineer right away, and **Page Agent37** in the dashboard sidebar does the same. Say what is failing, since when, and which instances. Without paging on your contract the call answers `403 forbidden`; send it as `bug` instead.

```bash curl wrap theme={null}
curl -X POST \
  https://api.agent37.com/v1/feedback \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"message": "Creating 20 instances in parallel, 3 returned 503 no_capacity. Retrying a few seconds later worked.", "kind": "bug", "instance_id": "a1b2c3d4e5"}'
```

```python Python wrap theme={null}
import requests

response = requests.post(
    "https://api.agent37.com/v1/feedback",
    headers={"Authorization": "Bearer sk_live_..."},
    json={
        "message": "Creating 20 instances in parallel, 3 returned 503 no_capacity. Retrying a few seconds later worked.",
        "kind": "bug",
        "instance_id": "a1b2c3d4e5",
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch("https://api.agent37.com/v1/feedback", {
  method: "POST",
  headers: {
    Authorization: "Bearer sk_live_...",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    message: "Creating 20 instances in parallel, 3 returned 503 no_capacity. Retrying a few seconds later worked.",
    kind: "bug",
    instance_id: "a1b2c3d4e5",
  }),
});
if (!response.ok) throw new Error(await response.text());
console.log(await response.json());
```

```json 201 theme={null}
{ "id": "Qm3vX8kTzR1aP5yLw2Hc" }
```

**message** `string` *required*

The feedback, in plain text, up to 4,000 characters.

**kind** `string` (default: other)

One of `bug`, `feature`, `docs`, `other`, or `incident`. `incident` pages our on-call engineer and needs paging on your contract.

**instance\_id** `string`

The instance the feedback is about, if any. It must belong to your workspace.

**id** `string`

The id we filed the feedback under. Quote it if you write to support about the same thing.

## Errors

| Status | Code | Meaning |
| - | - | - |
| `400` | `invalid_request` | `message` is missing, empty, or over 4,000 characters, or `kind` is not one of the five values. |
| `403` | `forbidden` | `kind` is `incident` and your contract does not include paging. |
| `404` | `not_found` | `instance_id` names no instance in this workspace. |
| `429` | `rate_limited` | The workspace has sent 20 reports today. The count resets at midnight UTC. |


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.