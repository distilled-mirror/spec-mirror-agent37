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

# Delete an instance

> Permanently delete an instance and end its billing. Download anything you want to keep first.

```text title="Paste this into your coding agent" wrap theme={null}
Read https://www.agent37.com/docs/agents-api/instances/delete.md and follow it.
I want to delete an instance for good and stop paying for it.
Ask me which instance. Offer to download its files first, and wait for my yes before you delete it.
Done when the response says "deleted": true.
My key is in AGENT37_API_KEY.
```

```bash curl wrap theme={null}
curl -X DELETE \
  https://api.agent37.com/v1/instances/ab12cd34ef \
  -H "Authorization: Bearer sk_live_..."
```

```python Python wrap theme={null}
import requests

response = requests.delete(
    "https://api.agent37.com/v1/instances/ab12cd34ef",
    headers={
        "Authorization": "Bearer sk_live_..."
    },
)
response.raise_for_status()
print(response.json())
```

```javascript Node wrap theme={null}
const response = await fetch(
  "https://api.agent37.com/v1/instances/ab12cd34ef",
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

```json 200 wrap theme={null}
{
  "id": "ab12cd34ef",
  "deleted": true
}
```

Authenticate with `Authorization: Bearer sk_live_...` on `https://api.agent37.com`.

## Path parameters

**id** `string` *required*

The instance id, returned when you create an instance.

## What deletion does

`DELETE /v1/instances/{id}` returns `{ "id": "ab12cd34ef", "deleted": true }`. It acts once: a repeat delete returns `404`. Delete settles the final metered window and billing ends; nothing is ever prepaid, so there is nothing to refund. The reply comes back as soon as the instance is deleted, and the sandbox itself stops within a few seconds after it. Its URLs can answer for up to a minute while the route clears, and none of that time is billed.

> [!WARNING]
>
> Delete is destructive: the instance's files, memory, sessions, and backups are gone, and no API call brings them back. A backup belongs to the instance, not to your workspace, and [restore](https://www.agent37.com/docs/agents-api/instances/restore.md) only ever writes back in place, so [download](https://www.agent37.com/docs/agents-api/files.md#download-a-folder) anything you want to keep first. A copy of the instance's data stays in backup storage for seven days after the delete and is then purged, so allow for that window in any promise to erase your own users' data. To pause work while keeping everything, `stop` it instead. A stopped instance bills its disk alone; delete is what ends billing entirely.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.